# Implicit invariants — `mkdocs-rtd`

Scope: `mkdocs-rtd` is a static MkDocs theme distribution (HTML/CSS/JS assets + zero-line Python package). There is no Python runtime logic to break; the invariants are packaging/entry-point contracts.

Status legend: **proven** = step-by-step argument from cited lines (plus tests where noted); **argued-only** = argued from cited lines and/or a bounded hypothesis search, not a proof; **counterexample found** = minimized failing case saved as an `xfail` test in `tests/test_invariants.py`; **unverified** = not established.

| ID | Invariant | Location | Status | Opt-relevant | Evidence |
|----|-----------|----------|--------|--------------|----------|
| INV-1 | The distribution exposes the `rtd` MkDocs theme through the `mkdocs.themes` entry point `rtd = rtd` | `pyproject.toml:24-25` | argued-only | No | Argument: `[tool.poetry.plugins."mkdocs.themes"] rtd = "rtd"`; MkDocs resolves theme templates from the `rtd` package directory. Version single source `version = "0.0.15"` at pyproject.toml:3. Not executed here because no test suite; verified by reading pyproject and `git ls-files` (theme files `rtd/base.html`, `rtd/404.html`, css/js present). |
| INV-2 | The built wheel includes the non-Python theme assets under `rtd/` (templates/css/js/fonts), not just `rtd/__init__.py` | `pyproject.toml:8, 27-29; rtd/ directory` | argued-only | No | Argument: `packages = [{include = 'rtd'}]` (pyproject.toml:8) with poetry-core build backend (27-29); poetry-core includes package data under the included package directory. Not built/installed in this pass — status argued-only. `rtd/__init__.py` is empty (0 bytes) so importing the package has no side effects. |
| INV-3 | The theme's asset references in `rtd/base.html`/`404.html` resolve to files present in the package (no dangling local asset paths) | `rtd/*.html; rtd/css/**` | unverified | No | Not checked exhaustively: HTML/CSS asset references were not scanned for missing files in this pass. Listed honestly as unverified; would be a cheap CI check. |

## Details
### INV-1
- Invariant: The distribution exposes the `rtd` MkDocs theme through the `mkdocs.themes` entry point `rtd = rtd`
- Location: `pyproject.toml:24-25`
- Status: **argued-only**
- Optimization relevance: No
- Evidence: Argument: `[tool.poetry.plugins."mkdocs.themes"] rtd = "rtd"`; MkDocs resolves theme templates from the `rtd` package directory. Version single source `version = "0.0.15"` at pyproject.toml:3. Not executed here because no test suite; verified by reading pyproject and `git ls-files` (theme files `rtd/base.html`, `rtd/404.html`, css/js present).

### INV-2
- Invariant: The built wheel includes the non-Python theme assets under `rtd/` (templates/css/js/fonts), not just `rtd/__init__.py`
- Location: `pyproject.toml:8, 27-29; rtd/ directory`
- Status: **argued-only**
- Optimization relevance: No
- Evidence: Argument: `packages = [{include = 'rtd'}]` (pyproject.toml:8) with poetry-core build backend (27-29); poetry-core includes package data under the included package directory. Not built/installed in this pass — status argued-only. `rtd/__init__.py` is empty (0 bytes) so importing the package has no side effects.

### INV-3
- Invariant: The theme's asset references in `rtd/base.html`/`404.html` resolve to files present in the package (no dangling local asset paths)
- Location: `rtd/*.html; rtd/css/**`
- Status: **unverified**
- Optimization relevance: No
- Evidence: Not checked exhaustively: HTML/CSS asset references were not scanned for missing files in this pass. Listed honestly as unverified; would be a cheap CI check.
