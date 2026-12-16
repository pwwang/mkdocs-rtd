# Fix -> property test mapping: mkdocs-rtd

- **Repo:** mkdocs-rtd
- **Branch:** property-tests
- **Base:** origin/master
- **Run command:** none - this repository ships no test suite and none of its historical fixes change Python runtime behaviour importable by pytest.
- **Tests:** 0

## Why there are no property tests

The 7 historical fix commits in this repository touch only: CI workflows (3), dependency pins (1) and browser-side MkDocs theme JavaScript (3: navbar active item and scroll-to-nav behaviour in `rtd/js/theme_extra.js` / `rtd/js/theme.js`).
The JavaScript fixes are DOM/scroll-event behaviour; the repository has no JavaScript test harness, and reproducing them needs a browser DOM with MkDocs-rendered navigation, which is outside a deterministic offline pytest run. They are recorded as untestable with that reason rather than replaced by a fake Python test.

## Per-commit table

| sha | date | module | subject | test / reason |
|---|---|---|---|---|
| `5b3c3475b7df` | 2024-04-15 | .github/workflows/docs.yml | ci: fix permission issue | CI workflow permission only - no package runtime code |
| `490f4e9de010` | 2024-04-15 | .github/workflows/docs.yml | ci: fix docs not built | CI docs build workflow only - no package runtime code |
| `c685d125c350` | 2024-04-15 | poetry.lock, pyproject.toml | deps: fix versions of pymdown-extensions | dependency pin (pymdown-extensions) + poetry.lock only - no repository code |
| `6ef11b992de9` | 2023-10-16 | rtd/js/theme.js | Fix when no items in navbar is active | browser DOM behaviour of MkDocs theme JavaScript (rtd/js/theme.js); repo has no JavaScript test harness and this cannot be exercised offline in pytest |
| `2052b2c04327` | 2023-09-30 | rtd/js/theme_extra.js | Fix when no items in navbar is active | browser DOM behaviour of MkDocs theme JavaScript (rtd/js/theme_extra.js); repo has no JavaScript test harness and this cannot be exercised offline in pytest |
| `552214dd9f53` | 2023-09-18 | rtd/js/theme_extra.js | Fix scrolling to current nav item | browser DOM scrolling behaviour of MkDocs theme JavaScript (rtd/js/theme_extra.js); repo has no JavaScript test harness and this cannot be exercised offline in pytest |
| `ad6f12b0c8a0` | 2023-09-14 | .github/workflows/ci.yml | Fix CI | CI workflow only - no package runtime code |

## Pre-fix verification (parent run)

Each test's `pre_fix_commit` was checked out in a temporary git worktree, `tests/property/` was copied there, and the test was run with the repository venv (`PYTHONPATH=<worktree>`). "failed" = an assertion failed on pre-fix code; "errored" = collection/import error because a symbol or API used by the test did not exist yet at the pre-fix commit. Raw results: `tests/property/verification.json`.

| test nodeid | pre-fix commit | result at pre-fix | observed |
|---|---|---|---|

Summary: 0 mapped tests; .
