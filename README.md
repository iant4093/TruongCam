<div align="center">

<img src="src/TruongCam/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="96" alt="TruongCam app icon">

# TruongCam

A light iPhone camera for real Bayer RAW, manual controls and originals that stay in your Files library.

[![Download IPA](https://img.shields.io/badge/Download_IPA-0A84FF?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/iant4093/TruongCam/releases/latest/download/TruongCam.ipa)

[![CI](https://github.com/iant4093/TruongCam/actions/workflows/ci.yml/badge.svg)](https://github.com/iant4093/TruongCam/actions/workflows/ci.yml)
![Platforms](https://img.shields.io/badge/iOS_27%2B-555555)

</div>

TruongCam saves each photo as an untouched original (RAW DNG or JPEG) to a folder you choose in Files, with its own gallery, export and Recently Deleted. Reinstall and pick the same folder, and the gallery comes back.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/camera.webp" width="100%" alt="TruongCam camera showing a mountain and creek, RGB histogram, thirds grid, exposure controls and the shutter">
      <p align="center"><sub><b>Camera</b></sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/tools.webp" width="100%" alt="Capture tools presented as a sheet, with controls for the grid, histogram, level, focus peaking, zebras and focus loupe">
      <p align="center"><sub><b>Capture tools</b></sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/library.webp" width="100%" alt="Photo library with a date-grouped grid of Stagman Ridge hiking photos, including mountains, a lake, forest trails and sunsets">
      <p align="center"><sub><b>Photo library</b></sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/viewer.webp" width="100%" alt="Photo viewer showing a mountain in warm evening light, capture settings below the photo and glass navigation, info, share and delete buttons">
      <p align="center"><sub><b>Photo viewer</b></sub></p>
    </td>
  </tr>
</table>

## Features

- **RAW:** Bayer DNG at the largest size the camera offers, RAW / JPEG switch, every physical lens, front camera (HEIF where front RAW isn't offered).
- **Manual controls:** shutter, ISO, focus, white balance (temperature / tint), exposure compensation, aperture where supported, and the hardware Camera Control.
- **Aids:** RGB histogram, grid, level, zebras, focus peaking and a focus loupe.
- **Shooting modes:** timer, exposure and focus bracketing, intervals and burst at 1 / 2 / 5 fps.
- **Library:** RAW thumbnails, zoomable viewer with capture settings, share originals, Save to Photos, Recently Deleted, and recovery for interrupted saves.

## Install

Download the IPA and sign it with your own Apple account in your sideloading tool (release IPAs are unsigned). Allow camera access, then choose an **On My iPhone** folder outside TruongCam for the library.

## Tech

| Area | Stack |
|---|---|
| App | Swift 6, SwiftUI, UIKit, AVFoundation, Core Image, Image I/O, Accelerate |
| Storage | Security-scoped Files access, coordinated file operations, SQLite |
| Quality | SwiftLint, strict concurrency, warnings as errors, XCTest, static analysis |
| Delivery | GitHub Actions, unsigned arm64 IPA, `SHA256SUMS`, build attestations |

## Build and test

Needs a Mac with Xcode 27 and an iOS 27 simulator. Camera and RAW features need a real iPhone.

```bash
bash scripts/build.sh          # unsigned Debug and Release builds
bash scripts/package-ipa.sh    # package the IPA
bash scripts/test.sh native    # XCTest on the iPhone 17 simulator
```

Every push to `main` that passes CI publishes a release with `TruongCam.ipa`.

TruongCam is licensed under the [MIT License](LICENSE).
