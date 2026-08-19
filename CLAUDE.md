# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`graphify` (PyPI package `graphifyy`) is both an installable AI-coding-assistant skill (Claude Code, Cursor, Codex, Gemini CLI, Copilot, and 15+ others) and a standalone Python library. It parses a codebase (and docs/PDFs/images/video) into a NetworkX knowledge graph, then exports it as `graph.html`, `GRAPH_REPORT.md`, and `graph.json` so an assistant can query the graph instead of re-reading files. The skill orchestrates the library; the library works on its own.

Full pipeline architecture, module responsibilities, the extraction JSON schema, confidence labels (`EXTRACTED`/`INFERRED`/`AMBIGUOUS`), and the steps for adding a new language extractor are documented in `ARCHITECTURE.md` — read that before making changes to the extraction/build/analyze pipeline. Security invariants (URL/path/label validation) are in `SECURITY.md`.

## Commands

Dependency management and running commands both go through `uv`:

```bash
uv sync --all-extras --frozen     # install all deps (matches CI)
uv run graphify --help            # run the CLI from source
uv run graphify install           # register the skill with an assistant, end-to-end smoke test
```

Tests:

```bash
uv run pytest tests/ -q                       # full suite (one test file per module)
uv run pytest tests/test_build.py -q           # single file
uv run pytest tests/test_build.py -k some_case # single test by name
```

Lint / type-check / security (all run in CI):

```bash
uv run ruff check --config pyproject.toml
uv run pyright
uv run bandit -r graphify -ll
uv run pip-audit --strict
uv run pre-commit run --all-files    # also runs the skillgen anti-drift check below
```

## Generated skill files — do not hand-edit

The per-assistant skill bodies (`graphify/skill.md`, `graphify/skill-codex.md`, `graphify/skill-*.md`, `graphify/skills/*/references/*.md`, `graphify/always_on/*.md`) are **generated** from fragments in `tools/skillgen/fragments/` via `tools/skillgen/gen.py`. Editing a generated file directly will fail both `pre-commit` and CI (`python -m tools.skillgen --check`).

If you need to change skill content, edit the source fragment, then regenerate:

```bash
python -m tools.skillgen           # regenerate from fragments
python -m tools.skillgen --check   # verify output is up to date (what CI runs)
python -m tools.skillgen --bless   # accept new output as the expected baseline
```

CI also runs `--audit-coverage`, `--schema-singleton`, `--monolith-roundtrip`, and `--always-on-roundtrip` against `origin/v8` (full-history checkout required for these).

## Testing conventions

- One test file per module under `tests/`, named `test_<module>.py`.
- Tests are pure unit tests: no network calls, no filesystem side effects outside `tmp_path` (per `ARCHITECTURE.md`).
- `norecursedirs` in `pyproject.toml` excludes scratch/output dirs (`graphify-benchmark`, `worked`, `scripts`, etc.) from collection — new fixtures/tests belong under `tests/`.

## Branch/CI notes

- CI (`ci.yml`) runs against the `main` branch and versioned branches (`v1`…`v8`); it matrices tests across Python 3.10 and 3.12 via `uv sync --all-extras --frozen` + `pytest`.
- `uv.lock` is committed and must not churn — CI uses `--frozen` everywhere; don't run bare `uv add`/`uv sync` without `--frozen` unless you intend to update the lockfile.
