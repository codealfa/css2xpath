# Changelog

All notable changes to this project are documented here.

## [3.1.0] - 2026-12-02

### Fixed

- A selector list is split only at its top-level commas: a comma inside an attribute selector (`[data-x="a,b"]`), a string, an escape (`.a\,b`) or a comment no longer splits it. `[data-x="a,b"]` was converted to `descendant-or-self::*`, which selects every element.
- A pseudo-class's argument reads strings and escapes whole, so a parenthesis in `:is([title=")"], .x)` no longer ends it.

### Changed

- Requires `codealfa/regextokenizer` `^3.1`; selector lists are split with its `cssSelectorToken()`.

## [3.0.1] - 2026-09-01

### Changed

- Lowered the minimum supported PHP version to 8.1; no PHP 8.2-specific production syntax is required.

## [3.0.0] - 2026-08-24

### Added

- Added strict typing and standardized file headers throughout the source and test suite.
- Added typed collection APIs with `add()`, `count()`, and iterable selector values.
- Added regression coverage for collection identity and iteration behavior.

### Changed

- Requires PHP 8.2 or newer.
- Updated the `codealfa/regextokenizer` dependency to the stable `^3.0` release.
- Replaced public `SplObjectStorage` inheritance with composition using private object storage.
- Removed the deprecated `attach()` collection API and storage metadata operations.
- Updated collection iteration annotations to preserve selector type inference in `foreach` loops.
- Updated license headers and package metadata to `codealfa\\css2xpath`.

### Upgrade notes

This is a breaking release. Code using `offsetSet()`, `attach()`, `detach()`, `contains()`, or storage metadata methods on the selector collections must migrate to the typed `add()` API and iterable collection interface.

Downstream consumers such as `core` must update collection cloning calls from `offsetSet()` to `add()`. They must also raise their PHP requirement to 8.2 before adopting this release because of the `regextokenizer 3.0` dependency.

## [2.0.0] - 2026-08-22

### Added

- Support for complex pseudo-classes, including `:is()`, `:where()`, and nested selector lists.
- Support for `:nth-child()`, `:nth-last-child()`, `:nth-of-type()`, and `:nth-last-of-type()` formulas.
- Separate pseudo-class and pseudo-element selector types.
- Typed selector collections for classes, attributes, pseudo-classes, and selector lists.
- Improved handling of structural and form-state pseudo-classes.

### Changed

- XPath output now consistently starts selector paths with `descendant-or-self::`.
- Selector predicates are composed as a single XPath predicate, improving handling of combined filters and nested selectors.
- The public `SelectorFactoryInterface` now exposes separate pseudo-class and pseudo-element factory methods.
- The `codealfa/regextokenizer` dependency now uses the stable `^2.0` constraint and resolves to `2.1.0`.

### Fixed

- Selector-list parsing and complex pseudo-selector handling.
- PHP 8.5 deprecation warnings from SPL collection usage.
- Return typing and several CSS delivery selector cases.

### Upgrade notes

Version 2.0 changes the generated XPath format and several public selector APIs. Consumers with custom selector factories or code that compares generated XPath strings should review the new output and update their integrations.

## [1.0.0] - Previous release

- Initial stable release.

[3.0.0]: https://github.com/codealfa/css2xpath/releases/tag/3.0.0
[3.0.1]: https://github.com/codealfa/css2xpath/releases/tag/3.0.1
[2.0.0]: https://github.com/codealfa/css2xpath/releases/tag/2.0
[1.0.0]: https://github.com/codealfa/css2xpath/releases/tag/1.0
