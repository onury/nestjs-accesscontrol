# Changelog

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](http://semver.org).

## 1.0.4 (2026-12-09)

### Fixed
- Requires accesscontrol 3.1.4 or later (peer range `^3.1.4`). Before 3.1.4, `@FilterResponse()`, `filterByPermission()` and `request.permission.filter()` threw `Invalid glob notation` when a grant's attributes had a wildcard (e.g. `['*', '!items[*].brand']`) and the record had a key that is not a valid identifier (e.g. `'prop/1'`). The range also brings in accesscontrol 3.1.3's fix for a reused query resolving the wrong check ([GHSA-77mj-gj9q-wrg9](https://github.com/onury/accesscontrol/security/advisories/GHSA-77mj-gj9q-wrg9)). Update both: `npm install nestjs-accesscontrol@latest accesscontrol@latest`.

## 1.0.3 (2026-11-15)

### Fixed
- Requires accesscontrol 3.1.2 or later (peer range `^3.1.2`). Before 3.1.2, `Permission.filter()` removed denied nested attributes from the record you passed in when the attribute list didn't start with `*` (e.g. `['profile.*', '!profile.secret']`), so `@FilterResponse()`, `filterByPermission()` and `request.permission.filter()` could change your own objects; 3.1.2 also closes an IP-gate bypass in `cidr` conditions. Update accesscontrol along with this package: `npm install nestjs-accesscontrol@latest accesscontrol@latest`, and read accesscontrol's [3.1.2 notes](https://github.com/onury/accesscontrol/releases/tag/v3.1.2) first: a stored policy with a leading-zero IP literal now fails to load, some `during` expressions are now rejected, and a deny set with `.attributes([...])` denies only what it lists.

## 1.0.2 (2026-09-25)

### Fixed
- `@FilterResponse()` now filters the `data` of a returned `EnvelopeBody` (nestjs-http-envelope v1.0.2 or later) and keeps its `extras`. Before this, the body object itself was filtered: forbidden attributes inside `data` were not stripped, and the envelope nested the result as `data: { data, extras }`. Any response wrapper can opt in through the `Symbol.for('nestjs-http-envelope:map-data')` method; this package still has no dependency on the envelope.

## 1.0.1 (2026-09-08)

### Fixed
- Peer dependency ranges now accept NestJS 12 (`@nestjs/common`, `@nestjs/core` `^10 || ^11 || ^12`).

## 1.0.0 (2026-06-28)

- Initial release.
