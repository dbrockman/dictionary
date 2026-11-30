# Changelog

All notable changes to this project are documented in this file. The project
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.1.11](https://github.com/dbrockman/dictionary/compare/v0.1.10...v0.1.11) - 2026-11-30

### Changed

- Update GPUI Kit to 0.11.0
- Update dependencies

## [0.1.10](https://github.com/dbrockman/dictionary/compare/v0.1.9...v0.1.10) - 2026-11-18

### Changed

- Update GPUI Kit to 0.10.0

## [0.1.8](https://github.com/dbrockman/dictionary/compare/v0.1.7...v0.1.8) - 2026-11-11

### Changed

- Update GPUI Kit to 0.9.1

## [0.1.7](https://github.com/dbrockman/dictionary/compare/v0.1.6...v0.1.7) - 2026-11-07

### Removed

- Remove AppImage builds and self-update

## [0.1.6](https://github.com/dbrockman/dictionary/compare/v0.1.5...v0.1.6) - 2026-11-03

### Added

- Add Ctrl+C to copy the selected search result

## [0.1.5](https://github.com/dbrockman/dictionary/compare/v0.1.4...v0.1.5) - 2026-11-03

### Changed

- Update GPUI Kit to 0.9.0
- Update dependencies

## [0.1.4](https://github.com/dbrockman/dictionary/compare/v0.1.3...v0.1.4) - 2026-11-02

### Changed

- Remember the selected dictionary between launches
- Keep the selected dictionary and result list width in a state file

## [0.1.3](https://github.com/dbrockman/dictionary/compare/v0.1.2...v0.1.3) - 2026-10-12

### Added

- Package the app as an AppImage that updates itself

### Changed

- Replace the query with the selected result when pressing Enter

## [0.1.2](https://github.com/dbrockman/dictionary/compare/v0.1.1...v0.1.2) - 2026-10-11

### Added

- Add custom dictionary names and show dictionary paths in settings

## [0.1.1](https://github.com/dbrockman/dictionary/compare/v0.1.0...v0.1.1) - 2026-10-11

### Added

- Add typo-tolerant search for misspelled queries

### Changed

- Bold the matched part of result labels

## [0.1.0](https://github.com/dbrockman/dictionary/releases/tag/v0.1.0) - 2026-10-11

### Added

- Add native dictionary app that imports Apple dictionaries
- Add settings page for managing dictionaries
- Show the entry in the title bar and add context menus
- Add theme settings with system appearance and a watched themes folder
- Show the version in settings and check GitHub for newer releases

### Changed

- Rank headwords above phrases in search results
- Import dictionaries only from the settings page
- Label results by entry and make the result list resizable
- Use scope tabs and a single-page settings layout
- Make result selection visible and explain dictionary switches
- Replace the status footer with notifications and domain row ids
- Name the query in empty states and show shortcuts in tooltips
- Release with release-plz and a git-cliff changelog
