# Changelog

All notable changes to this integration are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release workflow moves that
section under the version it ships, and the section becomes the notes of the version's
GitHub Release.

## [Unreleased]

## [0.3.1] - 2026-12-26

### Security

- Runtime dependency `ws` updated to 8.23.4 (GHSA-37g9-w4hg-h9qr: memory exhaustion through unbounded automatic pong replies).

### Fixed

- Memory growth: date formatters are now built once and reused instead of at every call.

## [0.3.0] - 2026-11-16

### Changed

- Declared for Belgium only (`countries: ["BE"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.
- Documentation: gas and electricity consumption are not planned (my.ores.be only
  accepts the itsme / eID sign-in, which cannot be automated).

## [0.2.0] - 2026-11-13

### Added

- The home is now, by default, the Gladys house: its coordinates are turned once into a
  postal address through OpenStreetMap Nominatim (cached under `/data`). The manifest asks
  for the house location (`location: true`). The address typed by hand stays available.
- An optional second address (second home, relatives...), with its own name and device.
- Scene triggers: an "Address" filter (home / second address). Scene action "Get the ORES
  network status": an "Address" field. Widget: an "Address" setting.
- The "Test the ORES outage map" action shows the address watched for each slot.

### Changed

- A configuration saved with version 0.1 (typed zip code, no address source) keeps watching
  the typed address.

## [0.1.0] - 2026-11-13

### Added

- ORES network status of your address, read from the public ORES outage map: outage in
  progress, planned works in progress, upcoming planned works, incident in the municipality
  (binary sensors of the "ORES network status" device).
- Address matching by zip code, locality, street and house number (odd/even ranges of ORES),
  insensitive to accents, case and punctuation.
- Scene triggers: outage or works started, ended, delayed, and planned works announced,
  filtered by type (outage / planned works) and place (my address / my municipality), with
  the reference, locality, start, end and customers impacted as variables.
- Scene actions: check any address on the ORES network, get the last known status of yours.
- "ORES network status" dashboard widget: live sensors, status of the address and the
  municipality, list of outages and works, refresh button.
- "Test the ORES outage map" action in the Configuration screen.
- English, French, German and Spanish texts and documentation.
- The network status baseline is kept under `/data`: a restart neither replays nor misses
  a transition.

### Fixed

- The "Test the ORES outage map" action counted the incidents against the system clock
  instead of the service clock (tests failed once the fixture date was past).

[Unreleased]: https://github.com/gboulvin/Gladys-ORES/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/gboulvin/Gladys-ORES/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/gboulvin/Gladys-ORES/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/gboulvin/Gladys-ORES/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/gboulvin/Gladys-ORES/releases/tag/v0.1.0
