# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security
- Remediated CVE-2026-114613 in `msgpack` by updating the lockfile from 1.2.2 to 1.2.4 (fixed in 1.2.3). `msgpack` is a transitive dev-only dependency (`pip-audit[filecache]` -> `cachecontrol` -> `msgpack`); no code changes were needed. All quality gates (pytest, flake8, mypy, mkdocs build) pass and `pip-audit` reports no known vulnerabilities.

### Changed
- Upgraded typer 0.28.0 -> 0.29.0 (minimum requirement raised to `>=0.29.0`). The `typer.Typer`, `typer.Option`, `typer.Argument`, and `typer.Exit` APIs used by the CLI are compatible, so no call-site changes were needed. typer 0.29.0 adopts Pydantic-based parameter validation, so the wording of CLI parameter validation error messages has changed. All quality gates (pytest, flake8, mypy) pass.
- Upgraded typer 0.27.3 -> 0.28.0 (minimum requirement raised to `>=0.28.0`). The `typer.Typer`, `typer.Option`, `typer.Argument`, and `typer.Exit` APIs used by the CLI are compatible, so no call-site changes were needed; all quality gates (pytest, flake8, mypy) pass and `pip-audit` reports no known vulnerabilities.
- Upgraded mojentic 3.0.0 -> 4.0.0 (requirement `>=4.0,<5`). Image Namer now uses OpenAI's Responses API when the provider is OpenAI. No call-site changes were needed.
- Upgraded mojentic 2.1.0 -> 3.0.0 (minimum requirement raised to `>=3.0.0`). The `LLMBroker(model=, gateway=)`, `LLMBroker.generate_object(messages, object_model=)`, `MessageBuilder(...).add_image(...).build()`, `OllamaGateway()`, and `OpenAIGateway(api_key=)` signatures used by Image Namer are compatible in 3.0.0, so no call-site changes were needed; all quality gates (pytest, flake8, mypy) pass. mojentic 3.0.0 still ships no `py.typed` marker, so the mypy `ignore_missing_imports` override is retained.
- Upgraded mojentic 1.5.0 -> 2.1.0 (minimum requirement raised to `>=2.1.0`). The `LLMBroker`, `MessageBuilder`, `OllamaGateway`, and `OpenAIGateway` APIs used by Image Namer are unchanged, so no call-site changes were needed; all quality gates (pytest, flake8, mypy) pass.
- Updated dependency lockfile to latest compatible versions (filelock 4.0.1 -> 4.0.3, flake8 7.4.0 -> 7.4.1, httpcore2 2.13.0 -> 2.13.1, httpx2 2.13.0 -> 2.13.1, openai 3.19.0 -> 3.19.2, pytz 2026.3.post1 -> 2026.4). `pydantic-core` remains at 2.46.5 because pydantic 2.13.5 pins it exactly. No known vulnerabilities found via `pip-audit`; all quality gates (pytest, flake8, mypy) pass unchanged.
- Updated dependency lockfile to latest compatible versions (anthropic 0.120.2 -> 0.121.0, ast-serialize 0.7.0 -> 0.8.0, librt 0.14.0 -> 0.15.0, platformdirs 4.11.0 -> 4.11.1). No known vulnerabilities found via `pip-audit`.
- Updated dependency lockfile to latest compatible versions (coverage 7.15.4 -> 7.16.0, openai 3.5.0 -> 3.6.0, pydantic 2.13.4 -> 2.13.5, pydantic-core 2.46.4 -> 2.46.5, typer 0.27.1 -> 0.27.2). No known vulnerabilities found via `pip-audit`; all quality gates (pytest, flake8, mypy) pass unchanged.
- Updated dependency lockfile to latest compatible versions (anthropic 1.7.0 -> 1.8.0, flake8 7.3.0 -> 7.4.0, openai 3.16.2 -> 3.19.0, platformdirs 4.11.11 -> 4.11.12, pycodestyle 2.14.0 -> 2.15.0, pyflakes 3.4.0 -> 4.0.0, pymdown-extensions 12.0.1 -> 12.1, serpapi 1.1.1 -> 1.1.2). The major `pyflakes` 4.0 bump surfaced no new lint findings. No known vulnerabilities found via `pip-audit`; all quality gates (pytest, flake8, mypy) pass unchanged.

### Security
- Upgraded transitive dependency filelock 4.0.3 -> 4.2.4 in the lockfile (pulled in via mojentic and pip-audit) to remediate CVE-2026-112940, CVE-2026-112913 and CVE-2026-112907 (fixed in 4.2.1). `pip-audit` now reports no known vulnerabilities; all quality gates (pytest, flake8, mypy, mkdocs) pass unchanged.
- Upgraded transitive dependency certifi 2026.7.22 -> 2026.10.19 in the lockfile to remediate PYSEC-2026-4320. `pip-audit` now reports no known vulnerabilities; all quality gates (pytest, flake8, mypy, mkdocs) pass unchanged.

### Fixed
- CI installs the Qt system libraries and runs Qt tests with `QT_QPA_PLATFORM=offscreen` on Ubuntu runners. Corrected the setup-uv cache input to `enable-cache` in validation and release builds.
- Batch rename no longer aborts mid-run on a per-file I/O error (permission denied, locked file, disk full); failures are reported individually while successful renames continue. Single-file rename also reports errors gracefully instead of propagating uncaught exceptions.
- Distinct markdown-reference update failure modes now report distinct reasons: `REASON_NO_REWRITE` when no replacement text could be generated (unknown ref type or filename not found in path), and `REASON_TEXT_NOT_FOUND` when the original reference text was absent from the file content (already updated or stale).
- Cache-save failures are now signaled to callers via `AnalysisResult.persisted` (`False` when the write failed) instead of being silently swallowed after a log warning.
- Cache-load I/O failures (`OSError`, `JSONDecodeError`, `ValueError`) are now logged at `WARNING` level, consistent with cache-save, find-references, and update-references failures.

## [2.2.0] - 2026-04-11

### Added
- Strict mypy type checking gate in CI pipeline
- Project charter (CHARTER.md) for clearer project goals and non-goals

### Changed
- Established Gateway Pattern with protocol-based ports (`AnalysisCachePort`, `ImageAnalyzerPort`, `FileRenamerPort`, `MarkdownFilePort`) for all I/O boundaries
- Extracted rename application logic from CLI into `operations/apply_renames.py` with `FileRenamerPort` for clean port injection
- Extracted image and folder processing into the `operations/` layer, keeping CLI commands thin
- Extracted LLM pipeline construction into `operations/pipeline_factory.py`, eliminating duplication across commands
- Injected `MarkdownFilePort` into UI reference operations for testability
- Consolidated LLM strategy and cache handling across CLI and GUI
- Strengthened `CacheStore` type hints to remove redundant type-ignore comments
- Migrated all tooling to idiomatic `uv` (replacing pip/pipx invocations)
- Consolidated agent guidance into unified AGENTS.md
- Removed CLI integration tests that violated the "only mock gateway/boundary classes" principle; retained thin CLI validation smoke tests
- Updated dependencies: mojentic, PySide6 6.11.0, openai, anthropic, mkdocs-material, pytest-cov 7.1.0, and numerous transitive dependencies

## [2.1.0] - 2025-11-06

### Added
- **GUI: Single-item rename button** - Right-aligned "Rename" button for renaming individual selected images
  - Shows contextual label: "Rename [old-name] to [new-name]" when single row selected
  - Enables quick rename workflow without processing entire batch
  - Automatically updates markdown references if enabled
  - Updates UI elements (preview, metadata, table row) after successful rename
  - Status bar feedback only (no popup dialogs)
  - Button disabled when no selection or when final name matches current name

### Changed
- Button labels updated for clarity:
  - "Preview" → "Analyze All"
  - "Apply" → "Analyze and Rename All"
- Better visual grouping: bulk operations on left, single-item operation on right

### Fixed
- Removed unused imports (QDialog, QDialogButtonBox, ProposedName) to clean up code

## [2.0.3] - 2025-11-05

### Changed
- Bump patch version to 2.0.3 for new release (no functional code changes)

## [2.0.2] - 2025-11-03

### Fixed
- Added `constants` module to `py-modules` in `pyproject.toml` to fix `ModuleNotFoundError` when installing via pipx
- GUI (`image-namer-ui`) now works correctly after pipx installation

## [2.0.1] - 2025-11-02

### Changed
- Added GUI screenshot to README.md for better visibility on GitHub and documentation site

## [2.0.0] - 2025-11-02

### Added
- **Qt6 Graphical User Interface**
  - New `image-namer-ui` command launches full GUI application
  - Visual workflow: select folder → process images → review/edit → apply renames
  - **Preview panel** with image display and automatic scaling
  - **Results table** showing final names and processing status
  - **Metadata panel** displaying source name, suitability, cache status, proposed name, reasoning
  - **Toolbar** with provider/model selectors, recursive scanning toggle, markdown reference updates toggle
  - **Menu bar** with File (Open Folder, Clear Cache, Quit), Help (About)
  - **Background processing** with progress bar and status updates
  - **Manual name editing** via double-click in results table
  - **Cache integration** automatically loads cached assessments and proposals
  - Built with PySide6 (Qt6 for Python)

- **Installation options**
  - Base install: `pipx install image-namer` (CLI only)
  - GUI install: `pipx install image-namer[gui]` (includes PySide6)
  - Optional dependency group `[gui]` for Qt6 interface

### Changed
- PySide6 moved to optional `[gui]` dependency to keep base install lightweight
- Updated documentation to cover both CLI and GUI workflows
- Project structure expanded with `ui/` package containing GUI components

### Technical
- New packages: `ui.models`, `ui.widgets`, `ui.workers`, `ui.dialogs`, `ui.resources`
- Background workers for non-blocking processing (RenameWorker, CacheLoaderWorker)
- Settings persistence for provider/model selection
- Responsive layout with resizable splitter between preview and results

## [1.0.1] - 2025-11-02

### Fixed
- Added `readme = "README.md"` to `pyproject.toml` so PyPI displays the full project description

## [1.0.0] - 2025-11-02

### Added
- **Core renaming functionality**
  - `image-namer file` command to rename a single image file with AI vision analysis
  - `image-namer folder` command to batch process all images in a directory
  - `--recursive` flag to process subdirectories in folder command
  - `--dry-run/--apply` modes for safe preview before applying changes
  - Support for PNG, JPG/JPEG, WebP, GIF, BMP, TIF/TIFF image formats

- **Intelligent features**
  - Pre-flight assessment to skip files with already-suitable names (avoid unnecessary LLM calls)
  - Smart caching system storing both assessments and name proposals (`.image_namer/cache/`)
  - Cache invalidation based on image hash, provider, model, and rubric version
  - Idempotency: files with names matching content are left unchanged
  - Collision handling with automatic `-2`, `-3` suffixes
  - macOS case-insensitive filesystem handling

- **Markdown reference updates**
  - `--update-refs` flag to automatically update markdown file references when renaming
  - `--refs-root` to specify root directory for reference scanning
  - Support for standard Markdown: `![alt](path)` and `[text](path)`
  - Support for Obsidian wiki links: `[[file.png]]`, `![[file.png]]`, `[[file.png|alias]]`
  - URL-encoded path handling and Unicode normalization (NFKC)
  - Preservation of alt text and aliases

- **AI provider support**
  - Default: Ollama with `gemma3:27b` model (local, privacy-focused)
  - OpenAI support via `OPENAI_API_KEY` environment variable
  - Mojentic integration for LLM abstraction with structured Pydantic outputs
  - Provider and model selection via CLI flags or environment variables

- **Configuration and environment**
  - Environment variable support: `LLM_PROVIDER`, `LLM_MODEL`, `OPENAI_API_KEY`
  - Flag precedence: CLI flags > environment variables > defaults
  - Comprehensive error handling with user-friendly messages

- **Developer experience**
  - 94 comprehensive tests with 88% code coverage
  - Co-located `*_spec.py` test files following `should_*` naming convention
  - Flake8 linting with max-complexity: 10
  - Python 3.13+ requirement with runtime validation
  - Type-safe code with Pydantic models throughout

### Changed
- Package metadata updated with correct author information and URLs
- Documentation comprehensively updated for all features
- Test framework configured for pytest discovery with `*_spec.py` and `should_*` patterns

### Fixed
- CLI validates supported image extensions and exits gracefully on invalid inputs
- Proper error handling around LLM and gateway calls
- Deterministic file processing order (sorted) for consistent test behavior across platforms
- ANSI color code handling in test output assertions
- OPENAI_API_KEY validation moved to gateway creation (allows tests to run without API key)
- Exception handling prevents wrapping of typer.Exit codes

### Deprecated
- `generate` command is now superseded by `file --dry-run` for better consistency

## [0.1.0] - 2024-11-01 (Initial Development)

### Added
- Initial project structure with src-layout
- Basic CLI scaffolding with Typer
- Vision naming with Mojentic integration
- Preliminary cache implementation
