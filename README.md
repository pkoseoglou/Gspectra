# Gspectra
Browser-based spectrum analysis tool for gamma-ray spectrometry, including Gaussian peak fitting, background estimation, integration and energy calibration.

# GSpectra

**Spectrum Analysis for Gamma Spectrometry**

GSpectra is a browser-based application for the visualization and analysis of gamma-ray spectra. It runs entirely in the browser, requires no installation or server, and can be hosted free of charge with GitHub Pages.

> **Current version:** v0.0009  
> **Copyright:** © 2026 Pavlos Koseoglou  
> **License:** Educational use only. Commercial and for-profit use is prohibited.

## Open the application

After GitHub Pages is enabled, the public application will be available from the repository's Pages address.

To run GSpectra locally, download the repository and open `index.html` in a modern browser such as Microsoft Edge, Google Chrome, or Mozilla Firefox.

## Main features

- Load and display multiple gamma-ray spectra.
- Select the active spectrum while keeping other spectra visible for comparison.
- Change the display color of each spectrum.
- Linear or logarithmic vertical scale.
- Step-middle spectrum display.
- Live display of channel, calibrated energy, cursor Y position, and measured counts.
- Shared analysis regions across all loaded spectra:
  - background regions (`B B`),
  - fit and integration region (`R R`),
  - Gaussian peak seeds (`P`),
  - temporary zoom region (`E E`).
- Constant, linear, quadratic, step, and linear-plus-step background models.
- Multiple Gaussian peak fitting.
- Quick single-peak fitting with `Ctrl+click`.
- Background-subtracted integration with uncertainties.
- Global linear or quadratic energy calibration.
- Simultaneous Channel and Energy axes.
- Selectable Analysis Log for easy copy and paste.
- Save and restore complete analysis sessions as JSON.
- Fully local processing. Spectrum data are not uploaded to a server.

## Supported file formats

### Plain one-column spectra

Supported extensions:

- `.txt`
- `.dat`
- `.csv`

Each non-empty numerical line is interpreted as the counts of one channel. The first value corresponds to channel 0.

```text
# Optional comment
12
15
23
41
```

Blank lines, surrounding spaces, and lines whose first non-space character is `#` are ignored.

### TKA files

Supported extensions:

- `.tka`
- `.TKA`

The expected structure is:

1. First non-empty numerical line: Real time in seconds.
2. Second non-empty numerical line: Live time in seconds.
3. Remaining numerical lines: spectrum counts, starting at channel 0.

```text
36001
36000
0
0
12
24
```

For TKA files, the Analysis Log reports Real time, Live time, and Dead time, where:

```text
Dead time = Real time - Live time
```

### PMCA MCA files

Supported extensions:

- `.mca`
- `.MCA`

GSpectra reads the spectrum values between `<<DATA>>` and `<<END>>` and imports available metadata such as:

- `LIVE_TIME`
- `REAL_TIME`
- `START_TIME`
- `SERIAL_NUMBER`
- `GAIN`
- `PRESET_TIME`

Example:

```text
<<PMCA SPECTRUM>>

GAIN - 2
LIVE_TIME - 36000
REAL_TIME - 36001
START_TIME - 10/09/2026 10:47:03
SERIAL_NUMBER - 3975

<<DATA>>
0
0
658
829
901
...
<<END>>
```

## Basic workflow

1. Select **Open spectra** and load one or more files.
2. Move the mouse to the beginning and end of a background interval and press `B` at each position.
3. Add more `B B` intervals if required.
4. Press `Ctrl+B` to fit the background. The background is displayed in blue.
5. Define the analysis region by pressing `R` at its two boundaries.
6. Place one `P` near the centre of each expected peak.
7. Press `Ctrl+G` to perform the Gaussian fit.
8. Read and copy the results from the Analysis Log.

The selected `B B`, `R R`, `E E`, and `P` positions are shared by all spectra. This allows exactly the same fit geometry to be applied to another spectrum simply by changing the active spectrum and repeating `Ctrl+B` and `Ctrl+G`.

The fitted background, Gaussian fit, integration, and numerical results remain independent for each spectrum.

## Keyboard and mouse controls

| Control | Action |
|---|---|
| `B` | Add a background boundary; each pair defines one background interval |
| `R` | Add an analysis boundary; two boundaries define the fit/integration interval |
| `P` | Add an initial Gaussian peak position |
| `E` | Add a zoom boundary |
| `Ctrl+B` | Fit the selected background regions |
| `Ctrl+G` | Perform the Gaussian fit |
| `Ctrl+I` | Integrate Gross, Background, and Net counts inside `R R` |
| `Ctrl+E` | Zoom to the selected `E E` interval |
| `Ctrl+click` | Quick single-peak fit |
| `Delete` | Delete the selection nearest to the mouse position |
| `Ctrl+Z` | Undo the last selection change |
| `Esc` | Cancel a pending background boundary |
| Mouse wheel | Zoom horizontally |
| Drag | Pan horizontally |
| `←` / `→` | Pan horizontally |
| `↑` / `↓` | Pan vertically |
| `Y` | Restore automatic Y scaling |
| `F F` | Display the complete spectrum with automatic X and Y scaling |

The `B`, `R`, `P`, and `E` keys use the channel currently under the mouse pointer. A preliminary click is not required.

## Background models

GSpectra includes:

- Constant
- Linear
- Quadratic
- Step
- Linear + Step

For step-based models, at least one `P` position is required to define the transition location.

The fitted background produced with `Ctrl+B` is retained during the subsequent Gaussian fit. It is not recalculated from different channels.

## Gaussian fitting

For one or more peaks, GSpectra uses the model:

```text
F(x) = B(x) + sum_i G_i(x)
```

with:

```text
G_i(x) = A_i exp[-(x - mu_i)^2 / (2 sigma_i^2)]
```

For each fitted peak, the Analysis Log reports:

- Centroid and uncertainty in channels.
- Energy and uncertainty in keV, if calibration is available.
- FWHM and uncertainty in channels.
- FWHM and uncertainty in keV, if calibration is available.
- Gaussian area and uncertainty in counts.
- Convergence status.

A green `Status: Converged` indicates numerical convergence. A red `Status: Stopped before full convergence` indicates that the fit result should be reviewed.

## Integration

After fitting a background and defining `R R`, press `Ctrl+I`.

GSpectra reports:

- Gross counts and uncertainty.
- Background counts and uncertainty.
- Net counts and uncertainty.

The integrated area above the fitted background is displayed with light-blue step-middle shading.

## Energy calibration

The calibration panel accepts any practical number of Channel–Energy pairs.

Available models:

```text
Linear:    E(ch) = a0 + a1 ch
Quadratic: E(ch) = a0 + a1 ch + a2 ch^2
```

Calibration is global and is applied to all loaded spectra. Points may be added, removed, edited, enabled, or disabled. The centroid of the most recent Gaussian fit can be added with **Use last centroid**.

A global calibration should only be used for spectra acquired with the same channel-to-energy relationship, including compatible detector, gain, and MCA settings.

## Analysis Log

The Analysis Log records:

- Application version.
- Opened spectrum and format.
- Number of channels and total counts.
- Real time, Live time, and Dead time for TKA/MCA files.
- Available MCA metadata.
- Energy calibration results.
- Gaussian fit results.
- Integration results.
- Warnings and failures.

The log is normal selectable text. Values can be selected with the mouse and copied using `Ctrl+C`.

## Manual

The complete user manual and mathematical appendix are available in:

[GSpectra manual](GSpectra_manual_v0.0009.html)

The manual should remain in the same folder as `index.html` so the in-application **Manual** link works correctly.

## Using GSpectra with GitHub Pages

1. Rename `GSpectra_v0.0009.html` to `index.html`.
2. Upload `index.html` and `GSpectra_manual_v0.0009.html` to the root of the repository.
3. Open the repository **Settings**.
4. Select **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder.
7. Select **Save**.

After deployment, the application will be available at the GitHub Pages address shown in the Pages settings.

## Repository structure

```text
GSpectra/
├── index.html
├── GSpectra_manual_v0.0009.html
├── README.md
└── LICENSE
```

## Privacy and offline use

All spectrum parsing, fitting, calibration, integration, and plotting are performed locally in the browser. GSpectra does not upload spectrum files to a remote server.

The application may also be downloaded and used offline by opening `index.html` directly in a modern browser.

## Limitations

- Fit results are numerical estimates and should always be inspected visually.
- Reported parameter uncertainties are based on a local covariance approximation.
- The current shared calibration does not automatically correct gain drift between measurements.
- Closely overlapping or asymmetric peaks may require models beyond simple Gaussian components.
- Step-background fits can become unstable if the selected background regions are inadequate.
- GSpectra is intended for educational use and is not certified for regulatory, safety-critical, clinical, environmental-compliance, or metrological reporting.

## License and permitted use

Copyright © 2026 Pavlos Koseoglou. All rights reserved.

GSpectra may be used, copied, and shared for educational and non-profit teaching purposes only, provided that the copyright notice and attribution are retained.

Commercial use, for-profit use, resale, paid redistribution, incorporation into a commercial product or service, and use for generating revenue are prohibited without prior written permission from the copyright holder.

See the `LICENSE` file for the complete terms.

## Author

**Pavlos Koseoglou**
