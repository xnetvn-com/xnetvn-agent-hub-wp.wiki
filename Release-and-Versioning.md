# Release and Versioning

The project follows Semantic Versioning 2.0.0 and Keep a Changelog. This page describes the version sources, the consistency check, the changelog rules and the tag-driven workflow. It deliberately makes no claim that a release has been published.

## Version sources

One numeric version identifies a build. It appears in four places, and `bin/check-version-consistency.sh` fails if they disagree:

| Source | Location | Read by |
|---|---|---|
| Plugin header `Version:` | `xnetvn-agent-hub-wp.php` | Build script, consistency check, WordPress |
| Runtime constant `XNETVN_AGENT_HUB_WP_VERSION` | `xnetvn-agent-hub-wp.php` | Runtime code, consistency check |
| `Stable tag:` | `readme.txt` | WordPress.org listing, consistency check |
| Changelog heading `## [x.y.z]` | `CHANGELOG.md` | Release notes extraction, consistency check |

The plugin header is the reference value: `bin/build-zip.sh` reads it to name the archive, and the consistency script compares the constant, the stable tag and the changelog heading against it. An optional first argument pins the version under validation — used by the tag workflow and by manual dispatch — and the script fails when `CHANGELOG.md` has no `## [version]` section (`bin/check-version-consistency.sh`).

`composer check:version` runs the same script without an argument, and `composer check` includes it, so a mismatch fails before a tag exists (`composer.json`). In the current revision all four values are `1.0.0`; that is a repository state, not evidence that a release was published.

## Changelog rules

`CHANGELOG.md` uses Keep a Changelog. Each released version gets `## [x.y.z] - YYYY-MM-DD`; unreleased work accumulates under `## [Unreleased]` with the standard sections `Added`, `Changed`, `Fixed`, `Deprecated`, `Removed` and `Security`. Write entries for users, not for the diff: state the behavior that changed and the boundary that still holds. Every user-visible change, configuration change or security-relevant fix needs an entry in the same pull request (`CONTRIBUTING.md`).

The changelog is also the release-note source. `changelog.yml` extracts the section between `## [version]` and the next `## [` heading and uploads it as an artifact, refusing an empty section (`changelog.yml`).

## Draft-release workflow

A `v*` tag starts three independent workflows (`.github/CI_GUIDE.md`, `release.yml`, `changelog.yml`):

| Workflow | What it does | Failure mode |
|---|---|---|
| `changelog.yml` | Validates the tag against header, constant, stable tag and changelog; extracts release notes | Fails the run; no notes artifact |
| `compliance-check.yml` | The repository invariants in `bin/check-repo-invariants.sh` (license text, changelog format, security policy, translation template, secret-scanning configuration) plus version consistency | Fails the run |
| `release.yml` | Checks the tag against `vMAJOR.MINOR.PATCH` and the plugin version before installing dependencies, generates CycloneDX and SPDX SBOMs, validates the Composer manifest, audits dependencies, runs `composer check` and `composer build`, then creates a **draft** release with the ZIP and SBOM assets | Fails before the draft on a wrong-format or mismatched tag; skips the draft if either SBOM generator fails or any of the four SBOM files is missing or empty |

The draft job is the only job in that workflow with `contents: write`, runs on a GitHub-hosted runner from a clean checkout, and never reads a cache written by another job (`release.yml`). Publishing the draft is a manual owner action; the draft workflow does not wait for the changelog workflow, so inspect both runs before publishing (`.github/CI_GUIDE.md`).

Two consequences follow. First, a tag does not equal a release: the artifact is a draft until a human publishes it. Second, the repository cannot prove publication — only the forge's release page can. No release is claimed here.

## What the build produces

`composer build` runs `test:packaging` first, then `bin/build-zip.sh`, which stages an allowlisted tree, installs production-only Composer dependencies into the staging copy, removes the lock file there, writes `dist/xnetvn-agent-hub-wp-<version>.zip`, verifies its structure and prints its SHA-256. The source checkout keeps its lock file and development dependencies (`bin/build-zip.sh`, `docs/en/development.md`).

The archive name and the header therefore cannot drift silently: the same header value feeds the consistency check and the build.

## Pre-tag checklist

1. `composer check` is green on the exact commit.
2. `composer test:packaging` and `composer build` pass; the printed SHA-256 is recorded.
3. `CHANGELOG.md` has a complete, dated section for the version and an empty `[Unreleased]` or a deliberate remainder.
4. `readme.txt` `Stable tag`, the plugin header and the constant all carry the same value.
5. The translation template is current: `bash bin/make-pot.sh`.
6. Required integration, HTTP and UI evidence is recorded for this revision. Local green checks do not stand in for them.
7. The package has been activated in the lab with `infra/remote/check-package.sh` when the release changes runtime behavior.

## Compatibility promises

Semantic Versioning governs the public surface described in `docs/en/architecture/overview.md`: routes, hook names and signatures, ability names and schemas, option names and the documented defaults. Removing or renaming any of them is a breaking change. Adding a new ability, toolset or optional setting is a minor change. A fix that preserves the wire contract is a patch.

The plugin's runtime floor (PHP 8.2, WordPress 6.9, adapter `>=0.7.0 <0.8.0`) is part of the contract; raising it is a breaking change under that policy and needs a major version plus a changelog entry (`xnetvn-agent-hub-wp.php`, `src/Bootstrap/Requirements.php`).

Hotfixes follow `hotfix/<ticket>` and are back-merged to `main`. Release candidates are cut from `release/<version>` (`CONTRIBUTING.md`).

See [[Contributing]] for the review gates that precede a tag and [[Testing]] for the evidence a tag should carry.
