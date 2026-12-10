# Changelog

## [Unreleased]

## [3.0.5] - 2026-12-10

### Changed

- Dependencies updated to their latest releases; built and released with pnpm 12.29.0.

### Removed

- Automated test suite and the Vitest dev dependency.

## [3.0.4] - 2026-11-28

### Changed

- Requires `@entrolytics/shared` 3.2.2.

## [3.0.3] - 2026-11-26

### Changed

- Built and released with pnpm 12.24.0. No code changes.

## [3.0.2] - 2026-11-26

### Fixed

- `/collect` events did not say how long their `visitorId` identifies the visitor, so the API's
  retention report, which counts only persistent visitor ids, could not use any events from this
  SDK. `trackPageView`, `trackEvent` and `identify` now send `visitorIdScope: "persistent"` when a
  `visitorId` is configured (constructor or `init`); it is left out for the generated per-day id.

[Unreleased]: https://github.com/entrolytics/node-sdk/compare/v3.0.5...HEAD
[3.0.5]: https://github.com/entrolytics/node-sdk/compare/v3.0.4...v3.0.5
[3.0.4]: https://github.com/entrolytics/node-sdk/compare/v3.0.3...v3.0.4
[3.0.3]: https://github.com/entrolytics/node-sdk/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/entrolytics/node-sdk/releases/tag/v3.0.2
