# TG-6 Dive Photo Corrector

Official downloads for TG-6 Dive Photo Corrector (TGCC), a focused batch color
corrector for Olympus TG-6 `.ORF` underwater photographs taken with the camera's
dive presets.

## Before and after

The same Olympus TG-6 dive photo before and after TGCC correction:

| Before — original ORF rendering | After — TGCC corrected JPEG |
|:---:|:---:|
| ![Original underwater photo with blue-green color cast](media/before.jpg) | ![TGCC-corrected underwater photo with restored color and contrast](media/after.jpg) |

## Download

Download the newest version from the
[latest release](https://github.com/GoofySGB/tgcc-downloads/releases/latest).

Choose the file for your computer:

- **Apple Silicon Mac** (M1, M2, M3, M4, or newer):
  `TGCC-macOS-Apple-Silicon.dmg`
- **Intel Mac**: `TGCC-macOS-Intel.dmg`
- **Windows 10 or 11 (64-bit)**: `TGCC-Windows-x64.exe`

The packaged application runs locally and does not require Python. Original RAW
files are never modified. Photos remain on the computer unless optional
iNaturalist species identification is enabled, in which case a reduced JPEG
preview is sent to iNaturalist.

## iNaturalist account

An iNaturalist account is required only if you enable the optional marine-species
identification feature. Photo color correction works without an account.

[Create a free iNaturalist account](https://www.inaturalist.org/signup), then use
the app's **Get New Token** button to obtain the token needed for identification.

## Verify a download

SHA-256 checksums are included in each release as `SHA256SUMS.txt`.

This repository intentionally contains no application source code. GitHub's
automatic source archives contain only this download-page README; use the files
listed under **Assets** in the release to install TGCC.
