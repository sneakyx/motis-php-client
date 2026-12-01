# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-01

### Added

- Integration test suite running against a real MOTIS server (v2.11.4, Aachen
  dataset) in GitHub Actions (#4, #11)
- Scheduled API sync workflow that regenerates the client from tagged MOTIS
  releases and opens a pull request with the changes (#6, #8)

### Changed

- Synced the generated API models with the MOTIS v2.11.4 release — `openapi.yaml`
  is now vendored directly from the tagged MOTIS release, making the supported
  MOTIS version explicit (#9)

### Fixed

- The weekly API sync run no longer fails when a sync pull request already
  exists (#7, #8)
- Integration CI no longer breaks after the Actions cache is evicted — the MOTIS
  timetable window is pinned to the GTFS validity of the test dataset (#10, #11)

## [0.1.0] - 2026-11-14

### Added

- `MotisClient` facade and service layer for the core MOTIS endpoints:
  plan (routing), geocode, reverse-geocode, trip, stoptimes, stop and health (#1)
- Type-safe response models for the full MOTIS v6 API, generated with OpenAPI
  Generator from the official OpenAPI specification (vendored as `openapi.yaml`)
- PSR-18 based HTTP transport (any PSR-18 client, Guzzle by default)
- Error handling: `MotisApiException` (HTTP >= 400) and `MotisNetworkException`
  (transport failures)
- PHPUnit test suite (unit tests, no network required) and GitHub Actions CI
  (PHP 8.1 - 8.4, coverage report)
