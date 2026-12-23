# Changelog

All notable changes to dsh-maclens are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- OCR `bbox` now has one convention everywhere: normalized, origin **top-left** (the single-shot path returned Vision's bottom-left, while the docs and the sliced path already said top-left). Face boxes are converted to top-left too.
- Sliced OCR de-duplication is compared in the same units as the boxes (line height / x position) instead of `overlap/sliceHeight` against whole-image `y` (which dropped repeated rows).
- `full_text` is derived from the final sorted, de-duplicated, truncated `lines` (previously built pre-sort and, when sliced, kept duplicates).
- EXIF orientation is read and baked into the image before Vision runs (rotated photos were read sideways; slicing cropped the wrong axis).
- `describe` no longer runs OCR twice.
- `classify` sorts observations by confidence before taking `top` (Vision documents no result ordering).
- `--top` rejects non-positive values (a negative value trapped `prefix`), and feature-print vectors are read with `loadUnaligned` + bounds checks.
- The row sort comparator is a strict weak order (bucket y before comparing x).

### Changed

- Docs rework: README (en/zh) now dual-audience — human quick-start plus a precise agent contract (TL;DR, exact commands, tool schemas, JSON output/error contracts). Added `AGENTS.md` for agents.
- Tool descriptions rewritten to be action-oriented for models; error messages now distinguish binary-missing (with fix), usage (exit 2), runtime failure (with image path), and non-JSON output.

## [0.1.2] - 2026-08-19

### Added

- `maclens_describe` combined read (OCR + classification + faces + layout).
- `--slice` / `--slice-height` tall-image slicing for long screenshots, exposed on `ocr`, `document`, and `describe`.
- `--max-lines` OCR cap and explicit missing-file errors.
- Swift Testing suite and GitHub Actions CI (Swift build + smoke tests + plugin load check).
- README (en/zh), CHANGELOG, SECURITY.

## [0.1.1] - 2026-08-19

### Fixed

- Plugin now `chmod`s the bundled `bin/maclens` at runtime: npm tarballs drop the executable bit, which broke `maclens_*` tools installed from the registry (`EACCES` on spawn).
- Slimmed the npm package to sources + compiled binary (excluded `swift/.build`).

## [0.1.0] - 2026-08-19

### Added

- Initial release: `maclens_ocr`, `maclens_classify`, `maclens_faces`, `maclens_document` tools backed by a Swift CLI over Apple's on-device Vision framework.
- `maclens_describe` combined read (OCR + classification + faces + layout).
- `--max-lines` OCR cap and explicit missing-file errors.
- `--slice` / `--slice-height` tall-image slicing for long screenshots.
- Swift Testing suite and GitHub Actions CI.

[0.1.2]: https://github.com/Harzva/dsh-maclens/releases/tag/v0.1.2
[0.1.1]: https://github.com/Harzva/dsh-maclens/releases/tag/v0.1.1
[0.1.0]: https://github.com/Harzva/dsh-maclens/releases/tag/v0.1.0
