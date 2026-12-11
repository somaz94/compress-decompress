# CLAUDE.md - compress-decompress

GitHub Action to compress or decompress files using various formats (zip, tar, tgz, tbz2, txz, tzst).

## Project Structure

```
app/
  main.py                    # Entrypoint
  config.py                  # Input configuration
  executor.py                # Command orchestration
  compress.py                # Compression logic
  decompress.py              # Decompression logic
  base_processor.py          # Shared processor base class
  file_utils.py              # File/path utilities
  archive.py                 # Archive inspection (entry listing, zip-slip detection)
  stats.py                   # OperationStats: the metrics behind the action outputs
  summary.py                 # $GITHUB_STEP_SUMMARY rendering
  masking.py                 # Secret masking for logs and error messages
  exceptions.py              # Custom exception types
  ui.py                      # Output formatting
  app_logger.py              # Logging setup
tests/
  conftest.py                # pytest fixtures
  test_config.py
  test_compress.py
  test_decompress.py
  test_base_processor.py
  test_executor.py
  test_file_utils.py
  test_main.py
  test_ui.py
  test_exceptions.py
  test_archive.py
  test_stats.py
  test_summary.py
  test_masking.py
Dockerfile                   # Single stage on purpose (Python slim base)
action.yml                   # GitHub Action definition (18 inputs, 7 outputs)
cliff.toml                   # git-cliff config for release notes
.coveragerc                  # Coverage configuration
requirements-dev.txt         # pytest, pytest-cov, ruff (pinned)
```

## Build & Test

```bash
make venv          # Create virtualenv and install dev dependencies
make test          # Run unit tests with coverage
make coverage      # Generate HTML coverage report
make lint          # Lint with ruff (make lint-fix to auto-fix)
make format        # Format with ruff (make format-check to verify)
make ci            # Lint + format check + unit tests
make clean         # Remove venv, cache, and build artifacts
make help          # Show all available commands
```

## Key Inputs

- **Required**: `command` (compress/decompress), `source`, `format` (zip/tar/tgz/tbz2/txz/tzst)
- **Options**: `dest`, `destfilename`, `dedupeExtension`, `exclude`, `includeRoot`, `includeHidden`, `preserveGlobStructure`, `stripPrefix`
- **Advanced**: `fail_on_error`, `compression_level`, `password`, `verbose`
- **Integrity**: `verify_checksum`, `path_traversal_check`
- **Reporting**: `step_summary`

## Outputs

`file_path`, `checksum`, `original_size`, `compressed_size`, `compression_ratio`,
`file_count`, `duration`

## Workflow Structure

| Workflow | Name | Trigger |
|----------|------|---------|
| `ci.yml` | `Continuous Integration` | push(main), PR, dispatch |
| `release.yml` | `Create release` | tag push `v*`, dispatch (image seeding) |
| `changelog-generator.yml` | `Generate changelog` | after release, PR merge, dispatch |
| `use-action.yml` | `Smoke Test (Released Action)` | after release (tag push only), dispatch |
| `contributors.yml` | `Generate Contributors` | after changelog, dispatch |
| `gitlab-mirror.yml` | `Backup GitHub to GitLab` | push, dispatch |
| `semantic-pr.yml` | `Semantic PR` | PR target |
| `pr-size.yml` | `PR Size Labeler` | PR |
| `pr-welcome.yml` | `PR Welcome` | PR target |
| `auto-assign.yml` | `Auto Assign` | PR target |
| `dependabot-auto-merge.yml` | `Dependabot auto-merge` | PR |
| `ok-to-test.yml` | `ok-to-test` | issue comment |
| `issue-greeting.yml` | `Issue Greeting Bot` | issue |
| `labels.yml` | `Sync Labels` | schedule, dispatch |
| `lock-threads.yml` | `Lock Threads` | schedule, dispatch |
| `stale-issues.yml` | `Close Stale Issues` | schedule, dispatch |

All but `ci.yml`, `release.yml`, `changelog-generator.yml`, and `use-action.yml`
delegate to `somaz94/.github/.github/workflows/*-reusable.yml@main`. The `@main`
float is deliberate — see the note in that repo before "fixing" it to a tag.

### Workflow Chain
```
tag push v* → Create release
                ├→ Smoke Test (Released Action)
                └→ Generate changelog → Generate Contributors
```

### CI Structure
```
unit-tests (py3.13 + py3.14) ─┐
            ├→ ci-result
integration jobs (uses: ./.action, builds the Dockerfile) ─┤
test-image-from-source (docker run on the built image) ─┘
```

Note: integration tests run this commit's code through `uses: ./.action`, a HEAD export
whose image is switched to the Dockerfile, because `uses: ./` would run the image pinned in `action.yml`.
`.action/` sits inside the workspace, so the jobs that archive `${{ github.workspace }}` expect it in their archives.
`test-image-from-source` runs the image directly to assert error text, logs and the raw output file.

## Conventions

- **Commits**: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `ci:`, `chore:`)
- **Branches**: `main` (production), `test` (integration tests)
- **Secrets**: `PAT_TOKEN` (cross-repo ops), `GITHUB_TOKEN` (changelog, releases)
- **Docker**: Single-stage build (pure stdlib, nothing to isolate), Python slim base (tag in `Dockerfile`)
- **Comments**: English only
- **Testing**: pytest with conftest.py fixtures, .coveragerc for config
- **Release**: `git switch` (not `git checkout`), git-cliff for RELEASE.md
- **cliff.toml**: Skip `^Merge`, `^Update changelog`, `^Auto commit`
- **paths-ignore**: `.github/workflows/**`, `**/*.md`, `backup/**`
- Do NOT commit directly - recommend commit messages only
