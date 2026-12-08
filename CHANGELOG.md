# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of LinkTap (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-28

### Added

- LinkTap water timers (TapLinker, ValveLinker) through the local HTTP API of
  the gateway (GW-02, GW-01): watering, time left, flow and volume with a flow
  meter, battery, radio signal and link, plan paused, alerts.
- Start (off by default, 120 minutes at most), stop (never held, ahead of
  every request, sent again until taken) and pause of the watering plan
  buttons; one request at a time to the gateway.
- "Check the gateway" button; guides in French and English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-linktap/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-linktap/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-linktap/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-linktap/releases/tag/v0.1.1
