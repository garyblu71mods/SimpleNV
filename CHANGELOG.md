# Changelog

All notable changes to KerbVisionIR are documented in this file.

## 2.0.5 - 2026-12-24

### Changed

- Updated the source using the working 2.0.5 version provided by ItchyBrother.
- Updated project version metadata to 2.0.5.

### Credits

- Original mod author: GaryBlu71.
- FlyMaker: contribution to the earlier KSP 1.12.5 compatibility fix.
- ItchyBrother: source update used for version 2.0.5.

## 2.0.3 - 2026-04-14

### Changed

- Brightness maximum raised again: `MaxBrightnessMultiplier` 8× → 20× — slider top end is now intentionally over-bright; lower to taste.
- Map view now fully suspends night vision and post-processing on entry and auto-resumes with fade-in on exit. A defensive state-flag reset prevents stale behaviour on repeated map visits.

## 2.0.2 - 2026-03-15

### Changed

- Brightness slider range doubled: `MaxBrightnessMultiplier` raised from 4× to 8× — allows up to 3× more amplification than before.
- Removed internal 100-point cap on `ColorGrading.brightness` — full slider range now usable.

### Fixed

- Ship no longer appears completely black on the dark side of a moon orbiting the dark side of a planet. The NV sensor noise floor (`nvFloor`) now guarantees a minimum ambient signal proportional to the brightness setting, even when KSP sets scene ambient light to zero.
- Post-processing no longer bleeds into map view. `PostProcessVolume.weight` and `enabled` are explicitly zeroed when night vision is disabled, eliminating residual color grading in the map camera.
- Night vision now automatically resumes with a fade-in animation after returning from map view if it was active before entering the map.

## 2.0.1 - 2026-03-15

### Changed

- Updated on-screen status text to simple messages: `Night Vision ON` and `Night Vision OFF`.
- Tuned the grain response curve for smoother slider progression, with less dead zone at low values and less saturation in the mid-range.
- Refreshed documentation for packaging and behaviour notes.

## 2.0.0 - 2026-03-15

### Added

- Stable monochrome-first night vision pipeline.
- Green tint applied through the `ColorGrading` channel mixer.
- In-flight controls for brightness, vignette, grain, scanlines, and tint strength.
- Key binding support with optional Alt requirement.
- Version/date footer in the GUI.

### Changed

- GUI cleanup and presentation update.
- Map view behaviour hardened to disable the effect in map view.
- Packaging and layout aligned for `GameData/KerbVisionIR`.
- Legacy scattering startup disabled to avoid rendering conflicts.

### Fixed

- Green tint disappearing after transition.
- Milk/fog appearance caused by stacked overlays.
- Scanline layering over UI elements.
- Rapid accidental ON/OFF toggling caused by repeated key input.

## 1.1.1 - 2025-09-18

- Last pre-2.0 baseline used before the KerbVisionIR night-vision-focused update track.
