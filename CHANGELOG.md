# Changelog

All notable changes to this project are recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [1.2.0] - 2026-11-11

### Fixed

- The README stack icons load from the icon project's own repository at a fixed commit. The old host refuses every request, so they showed as broken images

## [1.1.0] - 2026-11-03

### Added

- A system diagram in the README: the two buttons and the LDR, the Arduino Uno loop, the four patterns and the four LED layers on one data line

### Changed

- Routine tidy-up

## [1.0.3] - 2026-08-12

### Changed

- Badge row rebuilt as flat, left-aligned licence, version and DOI badges
- DOI badge now uses the Zenodo concept DOI, which always resolves to the latest release

## [1.0.2] - 2026-08-12

### Added

- Community health files, markdown lint configuration and issue and pull request templates
- CITATION.cff and a Citing This Work section
- Registered the repository with Zenodo for a permanent, citable DOI

### Changed

- Tech Stack section now uses an animated icon table instead of plain badges
- Contact and Support section presented as a callout
- Repository dual-licensed: written and visual content under CC BY-NC-ND 4.0, the Arduino sketch under MIT

## [1.0.1] - 2026-05-02

### Fixed

- Documentation and gallery corrections following the initial release

## [1.0.0] - 2026-05-02

### Added

- Initial release: 4x4x4 NeoPixel LED cube firmware for Arduino Uno with four animation modes, LDR-driven auto brightness and button controls
- Hardware build guide, software architecture documentation and FAQ
