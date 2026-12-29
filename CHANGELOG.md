# Changelog

Every release of apogee-support, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

### Added

- Lists written out, beside the forms that take an array:
  `sortByKeys("-score", "name")`, `push(4, 5, 6)`, `Arr.only(m, "a", "b")`,
  `Arr.except(m, "a")`, and `Text.containsAny`, `containsAll`, `startsWithAny` and
  `endsWithAny`.
- `bench/support.grav`: benchmarks of the helpers.

### Changed

- Faster, with the same results:
  - `Text.ascii` (30×) and `Text.slug` (9×) of text with accents, and `Text.isUlid` (20×).
  - `Collection.maxBy` and `minBy` look once instead of sorting (13× for 1,000 items).
  - `sortByKeys` reads each item's fields once, not once per comparison (5×).
  - `distinct`, `diff` and `intersect` of texts use a set (6-10× for 1,000).
  - `splice` moves the rest of the items once (3×), and `Number.currency` and
    `fileSize` no longer build their tables on every call (2-3×).
- `Text.orderedUuid` is the standard library's `Uuid.v7`.
- `splice` with a negative offset is an `IndexError` that says so.

## 0.2.1 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- README: code examples are coloured on GitHub.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

The foundations of [Apogee](https://github.com/venomous-maker): dates and times with real time zones (`Moment`, Carbon's API and more), intervals and periods, typed collections, dotted-path data helpers, and text and number helpers (Laravel's `Str` and `Number`). No dependencies.
