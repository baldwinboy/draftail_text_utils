# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.5](https://github.com/baldwinboy/draftail_text_utils/compare/v3.0.4...v3.0.5) (2026-12-18)


### Miscellaneous Chores

* release 3.0.5 ([08d596c](https://github.com/baldwinboy/draftail_text_utils/commit/08d596c4316baed7a0866dd007b5280b254d8349))

## [3.0.4](https://github.com/baldwinboy/draftail_text_utils/compare/v3.0.3...v3.0.4) (2026-10-24)


### Bug Fixes

* audit and bump dependencies ([50760b6](https://github.com/baldwinboy/draftail_text_utils/commit/50760b6a9aa9f2f98790fbc848528bcf768fea70))

## [3.0.3](https://github.com/baldwinboy/draftail_text_utils/compare/v3.0.2...v3.0.3) (2026-10-21)


### Bug Fixes

* allow coexistence with heading modifiers ([0231f5e](https://github.com/baldwinboy/draftail_text_utils/commit/0231f5e8a6eac5088275cea0c9b26d9290ce2212))

## [3.0.2](https://github.com/baldwinboy/draftail_text_utils/compare/v3.0.1...v3.0.2) (2026-10-19)


### Miscellaneous Chores

* release 3.0.2 ([61b9818](https://github.com/baldwinboy/draftail_text_utils/commit/61b9818c3b1cf9b7c3fd96a1d6d07414802aef8f))

## [3.0.1](https://github.com/baldwinboy/draftail_text_utils/compare/v3.0.0...v3.0.1) (2026-10-09)


### Miscellaneous Chores

* release 3.0.1 ([8523c15](https://github.com/baldwinboy/draftail_text_utils/commit/8523c150805b39b77f3f79c5dfa6352a1811500d))

## [3.0.0](https://github.com/baldwinboy/draftail_text_utils/compare/v0.3.1...v3.0.0) (2026-10-07)


### Features

* add dynamic links ([e94e9a0](https://github.com/baldwinboy/draftail_text_utils/commit/e94e9a0744a1425727086e2fe2e5edba8216f307))


### Miscellaneous Chores

* release 3.0.0 ([e1e363d](https://github.com/baldwinboy/draftail_text_utils/commit/e1e363d4c1f1eefb34616c8d0db833dfbea8cdc5))

## [Unreleased]

### Added

* Styled document links (`linktype="styled-document"`) that keep colour,
  highlight and size on save and on the public site.
* Context-bound dynamic links (`linktype="dynamic"`) carrying an expression
  resolved by the host project, so `{{ … }}` links can be styled.

### Fixed

* Font-family type IDs are normalised identically during feature registration
  and admin data injection, so labels containing punctuation or repeated
  spaces now apply correctly (and lazy translation labels no longer raise).
* Font size honours `MIN`/`MAX`/`STEP` for both typed input and the
  increment/decrement buttons.
* Text alignment and colour swatches no longer rely on typed CSS `attr()`,
  which is not supported in all browsers.
* The font-size input no longer closes the floating toolbar while it is being
  edited.
* Dropdown options are readable when the toolbar is floating/detached, and the
  current font-size preset is highlighted correctly.
* Text alignment now coexists with heading and list block types instead of
  replacing them.

### Changed

* Text alignment is stored in block `data` and rendered on the original
  element (`h2`, `h3`, `li`, etc.) rather than as an `ALIGNMENT_*` block type.
  Existing `div.dtu-block_text-align` content continues to load.
* Corrected documentation to reference the `text-style-entity` feature (the
  previous `styled-link` name did not exist).

## [0.3.1](https://github.com/baldwinboy/draftail_text_utils/compare/v0.3.0...v0.3.1) (2026-09-25)


### Bug Fixes

* redunancies ([383ba9e](https://github.com/baldwinboy/draftail_text_utils/commit/383ba9e94144787bd0e3b389f613b4280bcd9a40))
* vulnerabilities ([293a480](https://github.com/baldwinboy/draftail_text_utils/commit/293a480011f2cb4ff9bbd726aa9e746045d5c913))

## [0.3.0](https://github.com/baldwinboy/draftail_text_utils/compare/v0.2.0...v0.3.0) (2026-07-21)


### Features

* add wagtail-daisIE compatibility ([1da751b](https://github.com/baldwinboy/draftail_text_utils/commit/1da751b8974e870978aef20936605c1a7a8efb35))


### Bug Fixes

* bump action ([ab0eec9](https://github.com/baldwinboy/draftail_text_utils/commit/ab0eec9177cfddda2d45ba8fcdc22497de828c66))

## [0.2.0](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.7...v0.2.0) (2026-06-03)


### Features

* merge link styles with extension ([69dbe54](https://github.com/baldwinboy/draftail_text_utils/commit/69dbe54b5fc68b6111bbcb99243a5bf160ec5c55))


### Bug Fixes

* bump Wagtail dependency to &gt;=7.3.2 to resolve security advisory ([2fdc127](https://github.com/baldwinboy/draftail_text_utils/commit/2fdc127885cd5efaa59e0692f0a6afd164d1b521))

## [Unreleased]

### Added

- Link entity tooltip with Edit/Remove buttons for styled links
- LINK entity decorator registration — pre-existing link entities now render correctly
- Python decorator now handles numeric font-size values by appending `px`

### Fixed

- Font size not applying to link entities — numeric size values now get `px` unit
- Remove link now preserves style data (colour, highlight, size) instead of stripping the entire entity
- Remove link condition in source now matches `null` values from Wagtail's link chooser

## [0.1.7](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.6...v0.1.7) (2026-05-24)


### Bug Fixes

* amend workflow ([8b789f9](https://github.com/baldwinboy/draftail_text_utils/commit/8b789f96a4a0ce4013c58e4d68bf4ebba4f102b8))

## [0.1.6](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.5...v0.1.6) (2026-05-23)


### Bug Fixes

* amend workflow ([3925c4c](https://github.com/baldwinboy/draftail_text_utils/commit/3925c4c1faf81449a414f6859bbffaa4046d283a))

## [0.1.5](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.4...v0.1.5) (2026-05-23)


### Bug Fixes

* amend workflow ([0f1d50c](https://github.com/baldwinboy/draftail_text_utils/commit/0f1d50c57a951d53df8547d6beb185b4e3e9a522))

## [0.1.4](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.3...v0.1.4) (2026-05-23)


### Bug Fixes

* amend workflow ([ea02d05](https://github.com/baldwinboy/draftail_text_utils/commit/ea02d05aa4c7582ca5989fef631f871087dca09b))

## [0.1.3](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.2...v0.1.3) (2026-05-23)


### Bug Fixes

* amend tests ([6e0b39a](https://github.com/baldwinboy/draftail_text_utils/commit/6e0b39af6ea0c9fae20bfb131b5ebdb985463a6e))

## [0.1.2](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.1...v0.1.2) (2026-05-23)


### Bug Fixes

* cleanup code ([1c5f563](https://github.com/baldwinboy/draftail_text_utils/commit/1c5f563f86a657294963b7ff35de5d3c78faeee3))

## [0.1.1](https://github.com/baldwinboy/draftail_text_utils/compare/v0.1.0...v0.1.1) (2026-05-23)


### Bug Fixes

* cleanup code ([0e334fa](https://github.com/baldwinboy/draftail_text_utils/commit/0e334fae4f458fddc46c3b7505376dcec0146835))

## 0.1.0 (2026-05-23)


### Bug Fixes

* lint files ([17cf673](https://github.com/baldwinboy/draftail_text_utils/commit/17cf67390f3cdb098fa3da02dec76a982ea75e51))

## [Unreleased]

## [0.1.0] - 2026-05-23

### Added

- Text color feature with customizable color picker and predefined palette
- Highlight color feature with customizable color picker and predefined palette
- Font family feature with configurable font family presets
- Font size feature with configurable size range and presets
- Text alignment feature (left, center, right, justify) via block-level CSS class
- Color palette configuration via Django settings or external module
- Font family and URL loading from Django settings or external modules
- Toolbar control plugins and entity-based rich text features
- Wagtail admin asset injection (CSS, JS, inline data scripts)
- SVG icons for toolbar buttons
- Template tag for rendering font stylesheet links

### Changed

- ...

### Removed

- ...
