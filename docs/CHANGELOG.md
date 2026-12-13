# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog], and this project adheres to [Semantic Versioning].

## [Unreleased]

### Changed

- `punch migrate` and `punch test` reject non-integer `--port` values
  during argument parsing.

### Removed

- Dropped Python 3.9 and 3.10 support. Python 3.11 is now the minimum.

### Fixed

- Quote PostgreSQL identifiers when creating or dropping databases and
  invoking SQL test functions, so names that require quoting work.

## [0.6.0] - 2024-01-06

### Added

- Added default settings file

### Changed

- Use dj_settings to parse the settings
- Dropped python 3.7 support

### Removed

- Removed changelog from the published wheel

### Changed

- Swap psycopg2 for psycopg

## [0.5.0] - 2022-01-05

### Added

- Added python310 support

### Removed

- Dropped python36 support

## [0.4.0] - 2020-02-26

### Removed

- Removed the pastel dependency

## [0.3.1] - 2019-09-30

### Added

- Made the settings path configurable
- Made the report of the test results more fine-grained

## [0.3.0] - 2019-09-24

### Added

- Added database tests

## [0.2.1] - 2019-09-24

### Fixed

- Fixed a connection issue

## [0.2.0] - 2019-09-24

### Added

- Added database migrations

## [0.1.0] - 2019-09-18

### Added

- Added the initial project structure

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
[Unreleased]: https://github.com/spapanik/saitama/compare/v0.6.0...main
[0.6.0]: https://github.com/spapanik/saitama/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/spapanik/saitama/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/spapanik/saitama/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/spapanik/saitama/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/spapanik/saitama/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/spapanik/saitama/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/spapanik/saitama/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/spapanik/saitama/releases/tag/v0.1.0
