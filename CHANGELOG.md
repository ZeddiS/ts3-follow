# Changelog

All notable changes to **Follow** are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.2.1] - 2026-04-30
### Changed
- All UI text translated to English
- About URL points to dedicated zeddihub-teamspeak-follow repo

## [1.2.0] - 2026-04-30
### Changed
- Rewrite to polling worker (1s interval). Never auto-stops on errors -- only manual STOP or target gone for 10s+

## [1.1.0] - 2026-04-30
### Added
- Plugins top-bar menu (Stop / Status / About)
- Author: zeddis.xyz, Copyright (C) 2026 ZeddiHub.eu
- Multi-API support: 23 / 24 / 25 / 26
### Fixed
- ERROR_channel_already_in is now treated as success

## [1.0.0] - 2026-04-30
### Added
- Initial release: single-target follow with auto-stop on permission errors
