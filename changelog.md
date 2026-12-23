# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Types of changes**

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

## [Unreleased]

### Added

- Upgrade all `gh` extensions.
- List failed steps at the end and exit with code `1`.

### Changed

- Skip yarn when the installed version has no global packages.
- Back up fish functions to a new temporary directory on every run.

### Removed

- Installation of the deprecated `gh-copilot` extension.

### Fixed

- Upgrade the remaining Homebrew formulae when one fails to upgrade.
- Clean the `z` cache, which was always skipped.

[unreleased]: https://github.com/rodrigobdz/up-mac/compare/...HEAD
<!-- Example: https://github.com/rodrigobdz/up-mac/compare/v1.0.0...HEAD -->
