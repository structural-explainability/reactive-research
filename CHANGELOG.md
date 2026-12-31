# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

## [Unreleased]

### Changed

- Streamlined CHANGELOG.md.

---

## [0.4.0] - 2026-11-08

### Added

- `boundaries --from-readme SOURCE [--org ORG]` observes the repositories linked from an organization profile README, fetching only manifests and `DOUBTS.md` into a temporary directory and reporting unreachable repositories as diagnostics.
- `boundaries` command for read-only observation of declared research boundaries across repositories.
- Observation of SE manifest class, status, dependencies, and scope includes and excludes, together with `DOUBTS.md` entries, including their IDs, statuses, research criteria, and resolutions.
- Diagnostics that keep missing data (no manifest found) separate from duplicate doubt IDs and doubt entries without a status.
- Provisional candidate report for repeated includes, excludes with no exact include elsewhere, and identical scope sections, using normalized exact text comparison only.
- Deterministic, content-addressed boundaries snapshots with JSON output and Markdown index, scope, and combined views, linked to the observed source revision.

---

## [0.3.0] - 2026-10-06

### Added

- Deterministic versioned observations of working content and selected Git trees,
  including source revisions, declarations, dependency pins and freeze hashes.
- Snapshot-backed identifier resolution and narrow typed impact traversal with
  human-readable revalidation obligations and protected evidence boundaries.
- Mermaid evolution, propagation and impact graphs derived from shared JSON.
- Read-only acceptance examples for SE-100, Transformation and PURL Freeze 01.

### Changed

- Shared source-text extraction with historical observations and distinguished
  additional explicitly typed relationships without inferring scientific agreement.

---

## [0.2.0] - 2026-09-30

### Added

- Repository-local validation for Reactive Research declarations.
- Normalized machine-readable declaration export.
- Cross-repository identifier resolution against local declaration registries.
- Resolution states for `resolved`, `unresolved`, and `duplicate-definition`.
- Validation diagnostics for unsupported relationships and malformed identifiers.
- Package-version discovery shared by the CLI and declaration export.

---

## [0.1.0] - 2026-09-30

### Added

- initial release
- Reactive Research command-line interface with `extract`, `validate`, `resolve`, `graph`, `impact`, `snapshot`, and `inspect` command surfaces.
- Typed models for research identifiers, relationships, source locations, repository context, extraction results, and diagnostics.
- Research identifier parsing and validation.
- Repository identity and Git revision discovery.
- Source extraction for `RR.DEFINES` and `RR.IMPLEMENTS` annotations.
- Support for the expanded `REACTIVE-RESEARCH` annotation namespace.
- Source-specific annotation syntax for Python, TOML, Lean, LaTeX, and Markdown.
- Detection of duplicate local research-object definitions.
- Deterministic filtering of generated, environment, and test directories during extraction.
- JSON and human-readable command output.

---

## Notes on versioning and releases

We use **SemVer**:

- **MAJOR** - Breaking changes to artifact structure or validation semantics.
- **MINOR** - Backward-compatible additions to schema or validation rules.
- **PATCH** - Fixes, documentation, and tooling.

Package versions are derived from Git tags.
Tag `vX.Y.Z` to release.

## Release Procedure (Required)

Follow these steps exactly when creating a new release.

### Task 1. Update release metadata (manual edits)

1.1. CHANGELOG.md: add section, move unreleased entries, update links
1.2. `CITATION.cff` - update `version` and `date-released`
1.3. `pyproject.toml` - update build system `fallback-version`

### Task 2. Set Up & Validate

NOTE: These commands will update key project support
files to those maintained by the PUP pack projects
and get the project situated for pushing or releasing.
Informational and suppressed security findings are fine.
To run steps one at a time,
see [CONTRIBUTING.md](./CONTRIBUTING.md).

```shell
# Optional - helps with frequent uvx calls.
$env:GITHUB_TOKEN = gh auth token

# Update supporting files.
uvx pup-up@latest --write

# Get project situated for pushing.
uvx pup-sit@latest

# Test the CUSTOM built package.
uvx --from (Get-Item dist/*.whl).FullName reactive-research --version
```

If `pup-sit` stops, fix the problem it shows and run it again.
Optional: Check the docs (CTRL+C to quit).

```shell
uv run python -m zensical serve
```

Then run the checks for this project.
If they change any files, run `uvx pup-sit@latest` again.

```shell
# Verify CLI identity.
uv run reactive-research --help
uv run reactive-research --version

# Extract normalized declarations and exercise file output.
uv run reactive-research extract --format json --output registry\declarations.json

# Exercise repository-local validation.
uv run reactive-research validate --strict --format json

# Exercise registry loading and resolution of all local references.
uv run reactive-research resolve --all --registry registry --format json

# Exercise the complete Reactive Research observation, snapshot,
# impact, graph, and frozen-evidence acceptance workflow against
# the Structural Explainability repository family.
uv run reactive-research generate --root .. --output docs/en/output
# Inspect the generated content.
```

### Task 3. Commit, push, tag

```shell
git add -A
git commit -m "Prepare X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success
the following commands are the equivalent of:

```shell
# git tag vX.Y.Z -m "X.Y.Z"
# git push origin vX.Y.Z
```

```shell
uvx pup-check@latest
if ($LASTEXITCODE -ne 0) { throw "Repository validation failed" }

$version = uv run --no-sync python -c "import tomllib; print(tomllib.load(open('pyproject.toml', 'rb'))['tool']['hatch']['version']['fallback-version'])"
if ($LASTEXITCODE -ne 0 -or -not $version) { throw "Cannot read project version" }

$tag = "v$version"

git tag -a $tag -m $version
if ($LASTEXITCODE -ne 0) { throw "Tag creation failed" }

git push origin $tag
```

## Delete an Incorrect Tag (Only As Needed)

Use only to correct an erroneous tag, not to retry a failed workflow.
Do not reuse versions already published to PyPI or archived by Zenodo.
Do not delete a tag after its version is on PyPI.
Release a new version instead.

```shell
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
```

## Links

[Unreleased]: https://github.com/structural-explainability/reactive-research/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/structural-explainability/reactive-research/releases/tag/v0.4.0
[0.3.0]: https://github.com/structural-explainability/reactive-research/releases/tag/v0.3.0
[0.2.0]: https://github.com/structural-explainability/reactive-research/releases/tag/v0.2.0
[0.1.0]: https://github.com/structural-explainability/reactive-research/releases/tag/v0.1.0

<!-- markdownlint-enable MD024 -->
