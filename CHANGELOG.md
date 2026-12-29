# jwlFusion App Changelog

## Unreleased

### Added

### Changed

### Fixed

### Removed

____
## [v2.14.0] - 2026-12-29
### Changed

- Updated jwlCore libs to v1.4.0
  - Fixes in bookmark merge
  - Fixes in database trim

## [v2.13.0] - 2026-12-20
### Changed

- Updated jwlCore libs to v1.3.0
  - More accurate counts

## [v2.12.0] - 2026-12-18
### Changed

- Updated jwlCore libs to v1.2.1
  - Replace overlapped highlights
  - Insert every incoming BlockRange
  - Merge tagged empty notes
  - Check for missing media
  - Fix schema downgrade
  - Improve media merging
  - Fix trim

## [v2.11.0] - 2026-11-25
### Changed

- Updated jwlCore libs to v1.1.1
  - Fix potential error on older Android

## [v2.10.0] - 2026-11-23
### Changed

- Updated jwlCore libs to v1.1.0
  - Added guard for archives with missing media
  - Improve thread safety
- Updated libs

## [v2.8.1] - 2026-09-02
### Changed

- Minor tweaks

## [v2.8.0] - 2026-08-14
### Changed

- Updated libs
- Updated jwlCore libs to v0.33.0
  - Fixed two table merges

## [v2.7.2] - 2026-08-04
### Changed

- Fixed potential crash on expired file permissions
- Fixed potential crash with huge files

## [v2.7.1] - 2026-07-04
### Changed

- Updated libs
- Updated jwlCore libs to v0.32.1
  - More small fixes

## [v2.7.0] - 2026-06-26
### Changed

- Updated libs
- Updated jwlCore libs to v0.32.0
  - Fixes potential tag-reindexing issues

## [v2.6.0] - 2026-06-26
### Added

- Added toast alert on failed merge

## [v2.5.0] - 2026-06-24
### Changed

- Updated libs
- Prevent potential crashes with file validation time-out

## [v2.4.0] - 2026-06-16
### Added

- Prevent crashes on unsupported platforms
- Prevent crashes with file access permission time-out

## [v2.3.0] - 2026-05-07
### Changed

- Updated libs
- Updated jwlCore libs to v0.31.1
  - Upgrade to schema v16
  - **NOTE**: the merged archives cannot be restored on JW Library version < 15.8

## [v2.2.0] - 2026-03-10
### Changed

- Updated jwlCore libs to v0.28.1
  - Fix trimming orphaned records

### Fixed

- Fixed splashscreen color

## [v2.1.0] - 2026-03-03
### Changed

- Updated libs
- Edge-to-edge fixes

## [v2.0.0] - 2025-11-10
### Changed

- Adjusted landscape layout

## [v1.8.0] - 2025-11-09
### Changed

- Updated libs
- UI improvements

## [v1.7.0] - 2025-11-04
### Changed

- Updated jwlCore libs to v0.27.0
  - Fix for exceptions on empty Bookmark title
- UI fixes/improvements

## [v1.6.0] - 2025-10-31
### Changed

- Use latest framework libs
- UI tweaks

## [v1.5.0] - 2025-10-13
### Changed

- Use latest libs
- Updated jwlCore libs to v0.26.0
  - Don't clean up (remove) empty *tagged* notes
  - Reindex tag positions

## [v1.4.0] - 2025-09-23
### Changed

- Updated jwlCore libs to v0.25.0
  - Always merge InputField, even when empty (clearing target)

## [v1.3.0] - 2025-09-22
### Changed

- Updated jwlCore libs to v0.24.0
  - Fix problematic TagMap table merging
  - Don't merge empty InputFields
  - Better exception handling/reporting

## [v1.2.1] - 2025-09-14
### Changed

- Updated jwlCore libs to v0.23.0
  - Primary always over-writes existing Notes in secondary, even if less recent

## [v1.2.0] - 2025-09-13
### Changed

- Built with latest Android libs
- Updated jwlCore libs to v0.22.0

## [v1.0.2] - 2025-09-08
### Changed

- Updated jwlCore to v0.21.0

## [v1.0.1] - 2025-09-06
### Changed

- Let system handle bars

## [v1.0.0] - 2025-09-06
### Changed

- Match Play Store release version

## [v0.20.0] - 2025-09-03
### Changed

- Target Android 16 (SDK 36)
- Cosmetic adjustments
- Updated jwlCore to v0.20.0

## [v0.12.0] - 2025-09-01
### Added

- Validate selected archives
  - Ensure current schema version
- Added French localization

### Removed

- Removed support for old armeabi-v7a devices
  - Extra code with little real-world need

## [v0.11.0] - 2025-08-30
### Added

- Added Danish localization (thank you, Per)

### Changed

- Updated jwlCore to v0.18.0
- Cosmetic tweaks

### Fixed

- Added vertical scroll on short landscape screens

## [v0.10.0] - 2025-08-27
### Changed

- Persist settings/activity on UI change
- Changed "Done" button to "New Merge"
  - exit app with Back button only
- Updated jwlCore libs to v0.15.0
- Cosmetic adjustments

## [v0.9.1] - 2025-08-24
### Added

- Added armeabi-v7a builds (older devices and emulators)
- Added additional permissions for Share to...

### Changed

- Moved build number to tech info screen (triple-tap version)
- Updated/corrected localizations
- Updated jwlCore libs to v0.13.0
  - Compare Notes on GUID only

## [v0.9.0] - 2025-08-23
### Added

- Update the manifest file for the merged archive

### Changed

- Simplified datestamp

## [v0.8.2] - 2025-08-22
### Added

- Added Portuguese localization (thank you, Ben)

### Changed

- Expanded Share intents to reach JW Library

## [v0.8.1] - 2025-08-19
### Added

- Added Italian localitation (thank you, Stefano)
- Added some technical info (triple-tap version number)

### Changed

- Updated jwlCore to v0.11.0

## [v0.7.0] - 2025-08-13
### Changed

- Updated jwlCore to v0.9.0
  - Improved Bookmark merge

## [v0.6.0] - 2025-08-12
### Added

- Added Spanish localization

### Changed

- File-paths no longer showing; file-names only

## [v0.5.0] - 2025-08-08

- Initial BETA release for testing

____
[v2.14.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.14.0
[v2.13.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.13.0
[v2.12.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.12.0
[v2.11.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.11.0
[v2.10.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.10.0
[v2.8.1]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.8.1
[v2.8.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.8.0
[v2.7.2]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.7.2
[v2.7.1]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.7.1
[v2.7.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.7.0
[v2.6.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.6.0
[v2.5.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.5.0
[v2.4.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.4.0
[v2.3.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.3.0
[v2.2.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.2.0
[v2.1.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.1.0
[v2.0.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v2.0.0
[v1.8.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.8.0
[v1.7.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.7.0
[v1.6.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.6.0
[v1.5.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.5.0
[v1.4.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.4.0
[v1.3.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.3.0
[v1.2.1]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.2.1
[v1.2.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.2.0
[v1.0.2]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.0.2
[v1.0.1]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.0.1
[v1.0.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v1.0.0
[v0.20.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.20.0
[v0.12.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.12.0
[v0.11.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.11.0
[v0.10.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.10.0
[v0.9.1]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.9.1
[v0.9.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.9.0
[v0.8.2]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.8.2
[v0.8.1]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.8.1
[v0.7.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.7.0
[v0.6.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.6.0
[v0.5.0]:https://github.com/erykjj/jwlFusion-app/releases/tag/v0.5.0
