# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## 5.12 - 2026-12-06
### Added
- 5.12
- 
## 5.11 - 2026-11-19
### Added
- 5.11

## 5.10 - 2026-10-19
### Added
- 5.10
- Documented least-privilege TDS authentication for the TDM.
### Changed
- Removed the default TDM password and fail fast when required configuration is missing.
- Corrected runtime UID/GID creation before dropping root privileges.
- Limited runtime ownership to logs and Java preferences; application files remain root-owned.
- Made TDM artifact downloads fail on HTTP errors.

## 5.9 - 2026-07-13
### Added
- 5.9

## 5.8 - 2025-10-23
### Added
- 5.8

## 5.7 - 2025-10-23
### Added
- 5.7

## 5.6 - 2025-02-06
### Added
- 5.6
### Changed
- New ENV syntax in Dockerfile
- eclipse-temurin:17-jdk
## 5.5 - 2024-07-29
### Added
- 5.5
### Changed
- Revamped Dockerfile
- Revamped README
- Gracefully handle cases where the selected USER_ID and/or GROUP_ID exist

## 5.4 - 2023-03-27
### Added
- 5.4

## 5.2 - 2021-12-17
### Added
- 5.2

## 5.0 - 2021-09-21
### Added
- 5.0

## 4.6.11 - 2018-02-25
### Added
- 4.6.11

[Unreleased]: https://github.com/Unidata/tdm-docker/compare/v5.4...HEAD
[5.4]: https://github.com/Unidata/tdm-docker/compare/v5.2...v5.4
[5.2]: https://github.com/Unidata/tdm-docker/compare/v5.0...v5.2
[5.0]: https://github.com/Unidata/tdm-docker/compare/v4.6.11...v5.0
