# FORM-20142 — Complete Resolution of Pellicer (2012) Open Problem 13 (Lean 4 + Python Verification)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20142-informational.svg)](https://github.com/Okidoki9903/unsolved-science)
[![PR #5059](https://img.shields.io/badge/unsolved--science-PR%20%235059-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5059)

**Source:** Daniel Pellicer, *"Developments and open problems on chiral polytopes"*, *Ars Mathematica Contemporanea*, Vol. 5, No. 2, pp. 333–354 (2012), DOI `10.26493/1855-3974.183.8a2`, **Problem 13** (Section 5, p. 343, `FORM-20142`):

> **Problem 13.** Determine whether there exist chiral tessellations of spherical space-forms.

## Resolution

**Answer: NO.** There exist no chiral tessellations of spherical space-forms in any dimension $`d \ge 3`$.

We prove the strictly stronger theorem (`PellicerProblem13.pellicer_problem_13`) that **no convex regular $`d`$-polytope ($`d \ge 3`$) possesses a chiral quotient**: for every convex regular $`d`$-polytope $`\mathcal{P}`$ in Schläfli's complete classification (all Platonic solids, all $`d`$-simplices via first-principles simplicity of $`A_n`$ for $`n \ge 5`$, all $`d`$-cubes and $`d`$-cross-polytopes for $`d \ge 5`$, the 8-cell and 16-cell $`B_4^+`$ of order 192, the 24-cell $`F_4^+`$ of order 576 over $`\mathbb{Z}[\sqrt{2}]`$, and the 120-cell and 600-cell $`H_4^+`$ of order 7200 over $`\mathbb{Z}[\varphi]`$), no normal subgroup $`N \trianglelefteq \Gamma^+(\mathcal{P})`$ is simultaneously non-reflection-invariant ($`N \not\trianglelefteq \Gamma(\mathcal{P})`$) and satisfies the Schulte–Weiss intersection condition on $`\Gamma^+(\mathcal{P})/N`$.

## Files

- `PellicerProblem13.lean` — Complete standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms, 6,525 lines) formalization of the entire proof.
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python verification script that independently checks all finite group-theoretic claims ($`B_3^+, B_4^+, F_4^+, H_4^+`$), audits all files, compiles `PellicerProblem13.lean`, and verifies `#print axioms`.
- `REPORT.md` — Detailed mathematical and formalization report.
- `LICENSE` — MIT License.

## Quick Verification

```bash
python verify_all.py
```

Expected output: `ALL CHECKS PASSED`.
