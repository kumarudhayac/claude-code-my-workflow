---
paths:
  - "scripts/**/*.py"
  - "explorations/**/*.py"
---

# Python Code Standards

**Standard:** analysis code a coauthor or replicator can run unchanged on another machine.

> **Scope:** These standards apply to **analysis scripts**: data work, simulations, figure generation in `scripts/python/` and `explorations/`. They are the Python counterpart of [`r-code-conventions.md`](r-code-conventions.md). Repository tooling (`scripts/*.py` gate checkers, `.claude/hooks/`) follows its own existing style and is not held to this rule.

---

## 1. Reproducibility

- **One seeded generator per script.** Create it once at the top with a YYYYMMDD seed and pass it to every function that draws random numbers:

  ```python
  import numpy as np
  rng = np.random.default_rng(20261204)
  ```

  Do not use `np.random.seed()` or the legacy global `np.random.*` functions, and do not reseed in the middle of a script.
- **Imports at the top**, grouped standard library → third party → local.
- **Paths relative to the repository root**, built with `pathlib`:

  ```python
  from pathlib import Path
  ROOT = Path(__file__).resolve().parents[2]   # scripts/python/<file>.py → repo root
  RAW = ROOT / "data" / "raw"
  OUT = ROOT / "output"
  ```

- **Create output directories** before writing: `(OUT / "figures").mkdir(parents=True, exist_ok=True)`.
- **Never write into `data/raw/`.** Raw inputs are read-only.
- **Dependencies pinned** in `requirements.txt`. Add a package there whenever you first import it.

## 2. Script Structure

- Numbered stages in `scripts/python/` (`01_load.py`, `02_clean.py`, …), plus `00_run_all.py`, which runs them in order.
- Each script starts with a module docstring saying what it reads, what it writes, and how to run it.
- Put the work in functions and call them from `if __name__ == "__main__":`, so that importing a script has no side effects.

## 3. Function Design

- `snake_case` names in verb–noun form (`load_survey`, `fit_model`).
- Docstrings on every public function (purpose, arguments, return value).
- Type hints on function signatures.
- Default arguments rather than magic numbers. Name constants at module level in `UPPER_CASE`.
- Return values rather than mutating globals.

## 4. Domain Correctness

<!-- Customize for your field's known pitfalls -->
- Check that implementations match the formulas in the paper or notes they come from.
- Record known library quirks in Common Pitfalls below.

## 5. Outputs and Figures

- Tables go to `output/tables/` and figures to `output/figures/`. Logs go to `output/logs/`.
- Figures: white background, explicit size, 300 DPI:

  ```python
  fig.savefig(OUT / "figures" / "descriptive_name.png", dpi=300, bbox_inches="tight")
  ```

- Save expensive intermediates (`.parquet`, `.pkl`) to `output/` so later stages load them rather than recompute. These are regenerable and not committed (see [`repo-hygiene.md`](repo-hygiene.md)).

## 6. Common Pitfalls

<!-- Add your field-specific pitfalls here -->
| Pitfall | Impact | Prevention |
|---------|--------|------------|
| Hardcoded absolute paths | Breaks on other machines | `ROOT`-relative `pathlib` paths |
| pandas chained assignment (`df[df.x > 0]["y"] = 1`) | Silently does nothing | `df.loc[mask, "y"] = 1` |
| `open()` without `encoding=` | Garbled text on Windows (cp1252) | Always pass `encoding="utf-8"` |
| Notebook state out of order | Results not reproducible | Restart and run all before trusting a number |

## 7. Line Length

Keep lines ≤ 100 characters. A long line in a formula is acceptable if breaking it would hurt readability and an inline comment explains the math (same exception as [`r-code-conventions.md`](r-code-conventions.md) §7).

## 8. Numerical Discipline

- **No float equality.** Never use `==` on floats. Use `np.isclose` / `math.isclose`, or `abs(a - b) < tol`.
- **Clamp probabilities** to an open interval before inverse-CDF or log calls:

  ```python
  eps = 1e-12
  p = np.clip(p, eps, 1 - eps)   # now safe for scipy.stats.norm.ppf(p)
  ```

- **Be explicit about missing values.** Know whether a function skips `NaN` (`pandas` `.mean()`) or propagates it (`numpy` `np.mean`). Use `np.nanmean` or `skipna=` on purpose.
- **Vectorise, or pre-allocate.** Prefer array operations over loops. If you must loop, pre-allocate (`np.empty(n)`) rather than appending to a list that becomes an array.
- **Deterministic bootstrap.** Draw from the script's `rng`. For parallel work, spawn child generators with `rng.spawn(n)` (NumPy ≥ 1.25) or `np.random.SeedSequence(seed).spawn(n)`.

## 9. Code Quality Checklist

```
[ ] Imports at top
[ ] One rng = np.random.default_rng(YYYYMMDD) at top
[ ] All paths ROOT-relative via pathlib
[ ] Module docstring: reads / writes / how to run
[ ] Functions documented, type-hinted
[ ] Outputs only under output/; nothing written to data/raw/
[ ] Figures: white bg, explicit size, 300 DPI
[ ] requirements.txt covers every import
[ ] Numerical discipline: no float ==, clipped probabilities, explicit NaN handling
```
