# Changelog

## [Unreleased](https://github.com/LocalBytes/localdeck-config/compare/v0.8.1...main)

## [v0.8.1](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.8.1)

### Changed

- Dependency updates

## [v0.8](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.8)

### Changed

- Replaced the previously-undocumented `NUXT_*` environment variables with `LB_*` ones, with a deprecation warning for the old vars. Refs #22
- Major update to dependencies including Nuxt 4 in b43e45e
- Upgraded to Vite 8 and Vitest 4; e2e tests now share a single dev server, reducing test time significantly in #155
- Moved from RippleUI to DaisyUI for the UI components in b43e45e
- Compatibility for ESPHome 2026.09 in e366bdf
- The icon picker now opens instantly instead of blocking on ~5000 emoji/icon nodes in 98fdf5e, d2eedb1

### Fixed

- Files are now directly navigable, links to a specific file (and refreshing while on one) open that file instead of falling back to the file list.
- LED state is now restored after a button press (blip animation no longer leaves the light off) in #144. See: #61, [forum#285:7](https://forum.mylocalbytes.com/d/285/7)
- Button LEDs now correctly reflect colour and brightness from Home Assistant entities in #144
- Suppressed a spurious boot warning for the LED strip pin in #144
- Fixed the provisioning indicator (button 01 LED) broken by ESPHome 2026.5 in #143
- Very short button presses now reliably reach Home Assistant in #163
- Migrated to ESPHome's renamed `homeassistant.action` (from `.service`) and fixed a toggle action silently never firing in #173
- Buttons are now force-updated after at least one `batch_delay` cycle, so presses are no longer dropped in 4905f48
- Button numbers are now sorted numerically rather than lexicographically when generating config in d16e0be

## [v0.7](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.7)

### Added

- Fuzzy searching for entities in #43
- Increased performance when opening large files by only reading the first part of the config where possible in #51

### Fixed

- Dependency updates
- Compatability for ESPHome 2025.1 where the RMT channel was removed in #54

## [v0.6](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.6)

### Added

- Change log for the configurator in #37
- Use native `repeat` action for the `blip_light` effect in #39
- The brightness slider now scales boolean values (such as switch entities) in #40

### Fixed

- Entity spacing when no input to the entity box in 2a30c92
- The MatrixKeypad component correctly sets up the keymap, as such we've removed the log spam in #38

## [v0.5](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.5)

### Added

- Default effects for the LED's in #33

### Fixed

- Fixed config not being saved correctly in #32

## [v0.4](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.4)

### Fixed

- Added mitigation for the flashing LEDs issue in #28

### Changed

- Enforced styles with ESLint in #24, #25, #27

## [v0.3](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.3)

### Added

- Ensure the api_url is pulled from the environment and populated by run.sh by @AKTheKnight in #18
- Added colour support by @AAllport in #23

### Changed

- Refactor: [Dev] LocalDeck Configurator -> LocalDeck Configurator (Dev) in #21
- Fixed Ingress pathing in #14
- Overhauled the build process in #20

### New Contributors

- @AKTheKnight made their first contribution in #18

## [v0.2](https://github.com/LocalBytes/localdeck-config/releases/tag/v0.2)

### Added

- Added material icons in #1
- Published as addon in #4

### Fixed

- Print mode text size in #6

## v0.1

Initial Internal Releases
