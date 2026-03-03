# [1.2.0](https://github.com/maximiseai/enrich-ts-sdk/compare/v1.1.0...v1.2.0) (2026-03-03)


### Features

* add async export job endpoints and types for lead finder ([b3127ec](https://github.com/maximiseai/enrich-ts-sdk/commit/b3127ec9351b59bcfbae2e0c24673b0aae657a2f))

# [1.1.0](https://github.com/maximiseai/enrich-ts-sdk/compare/v1.0.2...v1.1.0) (2026-03-03)


### Features

* add reveal jobs endpoints and types ([ae4a30c](https://github.com/maximiseai/enrich-ts-sdk/commit/ae4a30c7f7754574a34f83e3e5cb7bf8a0e49a3a))

## [1.0.2](https://github.com/maximiseai/enrich-ts-sdk/compare/v1.0.1...v1.0.2) (2026-03-02)


### Bug Fixes

* update filter options type and batchId field references ([4068044](https://github.com/maximiseai/enrich-ts-sdk/commit/4068044fe8b2ff301d28191a5c30b0d19266c14e))

## [1.0.1](https://github.com/maximiseai/enrich-ts-sdk/compare/v1.0.0...v1.0.1) (2026-02-28)


### Bug Fixes

* normalize repository url ([3c32e63](https://github.com/maximiseai/enrich-ts-sdk/commit/3c32e63789a28903761ef7b062433e48336e7c47))

# 1.0.0 (2026-02-28)


### Bug Fixes

* correct method names and parameters ([737c8fd](https://github.com/maximiseai/enrich-ts-sdk/commit/737c8fd5b3fbf8b5b5dbdf8d95ab1b8640b523b6))

# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0] - 2026-02-28

### Added

- Initial release of the Enrich API TypeScript SDK.
- Email Finder: single and batch email lookups.
- Email Validation: single and batch email validation.
- Phone Finder: single and batch phone lookups.
- Reverse Email Lookup: single and bulk reverse lookups.
- Lead Finder: search, count, reveal, enrich, export, saved searches.
- People Search: employee finder and waterfall ICP search.
- Company Followers: follower jobs, count estimates, CSV export.
- Teams: member management and invitations.
- Wallets: balance and transaction history.
- Automatic retries with configurable max retries.
- Configurable timeouts.
- Request cancellation via AbortSignal.
- Multi-runtime support (Node.js, Deno, Bun, browsers, edge runtimes).
- Typed error classes for all HTTP status codes.
- Logging with sensitive data redaction.
