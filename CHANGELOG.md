# Changelog

All notable changes to `ichava/icon-sets-lucide` follow [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Synced to lucide-static 1.84.0: 109 icons added and 63 changed, 2,465 files in all (2,151 distinct icons in upstream `tags.json`, 314 aliases). The description, `ATTRIBUTION.md` and the docs follow; the licence is unchanged at 1.84.0 (same SHA-256).
- The README no longer shows a Packagist version badge. Packagist has no `ichava/icon-sets-lucide`, so the badge rendered as "invalid" and claimed an install path that does not exist; a line under the badges says installs come from the GitHub tags.

### Fixed

- The description, `ATTRIBUTION.md`, `docs/architecture.md`, `docs/attribution.md` and `docs/variants.md` named lucide-static 1.68.0 and 2,313 icons after the 1.72.0 sync (#6). They now say 1.72.0 and 2,356 files: 2,052 distinct icons (upstream `tags.json`) and 304 aliases. The licence text is unchanged at 1.72.0 (same SHA-256), and the two file-count floors in the tests rise to 2,356.

## [0.1.0] - 2026-11-13

First release of `ichava/icon-sets-lucide`.

### Added

- **Lucide 1.68.0**, from the npm package `lucide-static`: 2,313 SVGs flat under `resources/assets/svg/files/`, addressed as `ichava/icon-sets-lucide::<name>`. Every file was run through icon-sets-sync's sanitiser and satisfies core's SVG policy unchanged; `tests/Unit/SanitisedSvgTest.php` and `tests/Unit/NoStrayTextNodesTest.php` fail otherwise.
- **The upstream licence is recorded and pinned.** `config.json` names it under `license` (`spdx` `ISC`, the file, its SHA-256, and the version and date it was checked), the text ships at `resources/assets/svg/licenses/lucide/LICENSE` and in `ATTRIBUTION.md`, and `tests/Unit/AttributionTest.php` fails if the copy no longer matches the recorded hash or was checked at a different version than the one vendored.
- **Both upstream notices ship**: Lucide's ISC licence and Feather's MIT licence, which the same upstream file carries for about 150 derived icons. Each SVG's `@license` comment is removed by the sanitiser, so the notice travels in `ATTRIBUTION.md` and in `resources/assets/svg/licenses/lucide/LICENSE`.
- **`package.kind` is `icon`**, with no category, item or rule kind; `tests/Feature/SvgKindTest.php` pins it against `config.json` and against core's resolver.
- **The sibling guards**: `SiblingConstraintsTest`, `NoPersonalContactTest`, `DocsShapeTest`, `ResourceShapeTest`, `ReleaseVersionTest`, `PhpstanLevelTest`, `WorkflowPermissionsTest` and `SyncWorkflowCallerTest`, as in `icon-sets-tabler`.
- **`sync-upstream.yml`** is a caller of icon-sets-sync's reusable `sync-pack.yml`, pinned to commit `5fa93a6`, with `contents: read` and `issues: write` only.

### Changed

- **This pack requires `ichava/core` and nothing else.** `composer.json` `require` is now `php` and `ichava/core`; `illuminate/support` and `laranail/package-tools` were dropped from it and still arrive through core. The provider extends core's `IconPackServiceProvider` and declares its constants class and component class, so `src/` imports no `laranail/*` namespace; it registers the same name, path, Blade component and icon directory as before. The composer `type` is `ichava-icon-set`, which core's pack discovery reads. The README and `docs/installation.md` no longer restate the `laranail/*` repositories: they link to core's installation guide, the one place that lists them, and no longer say the pack is on Packagist, which no Ichava package is yet. `tests/Unit/CoreOnlyDependencyTest.php` fails if any of it comes back.
- **The upstream sync runs icon-sets-sync `06b17d7`** (icon-sets-sync#88), up from `5fa93a6`, which adds this pack's recipe, the `split-variants` and `exclude` transforms, and the `licence_sha256` pin on the upstream licence text. The `uses:` pin and `toolkit-ref` move together; the reusable workflow's inputs did not change between the two commits, so the caller's `with:` block is untouched.

