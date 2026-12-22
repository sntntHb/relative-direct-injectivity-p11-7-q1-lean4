# FORM-20821 Problem 11.7 (Question 1): Relative Direct-Injectivity vs. Relative Injectivity

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5013](https://img.shields.io/badge/unsolved--science-PR%20%235013-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5013) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543142.svg)](https://doi.org/10.5281/zenodo.25543142)

This directory contains a standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization and independent verification suite addressing **Problem 11.7 Question 1** from:

> R. J. Pandey & A. K. Pandey, *"Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems"*, *Scholars Journal of Physics, Mathematics and Statistics* **13**(10) (2026), 331–349, DOI `10.36347/sjpms.2026.v13i10.002`.

## Problem Statement (Problem 11.7, Question 1)

For a proper class $`\mathcal{P}`$ of short exact sequences in $`R\text{-Mod}`$, a module $`M`$ is called *$`\mathcal{P}`$-direct-injective* ($`\mathcal{P}`$-C2) if every $`\mathcal{P}`$-submodule of $`M`$ isomorphic to a direct summand of $`M`$ is itself a direct summand. Question 1 asks:

> For which pairs $`(R, \mathcal{P})`$ is every $`\mathcal{P}`$-direct-injective module $`\mathcal{P}`$-injective?

In particular, the survey's motivation highlights the open Cohn-purity question: whether rings over which every pure-direct-injective (pure-C2) module is pure-injective must be pure-semisimple.

## Main Results Formalized in `RelativeDirectInjectivity.lean`

1. **General Proper-Class Framework & Universal Machine** (`fullyInvariant_pSubmodule_is_pDirectInjective_not_pInjective`):
   - Every $`\mathcal{P}`$-injective module is $`\mathcal{P}`$-quasi-injective, and every $`\mathcal{P}`$-quasi-injective module is $`\mathcal{P}`$-direct-injective.
   - Any non-split, fully invariant $`\mathcal{P}`$-submodule $`M`$ of a $`\mathcal{P}`$-injective module $`E`$ is $`\mathcal{P}`$-quasi-injective (hence $`\mathcal{P}`$-direct-injective) and **not** $`\mathcal{P}`$-injective.
   - Any indecomposable $`\mathcal{P}`$-co-Hopfian module is $`\mathcal{P}`$-direct-injective (`indecomposable_pCoHopfian_is_pDirectInjective`).
2. *Classical Case ($`\mathcal{P} = \mathrm{All}`$)* (`maximalSubmodule_indecomposableInjective_C2_not_injective`):
   - Any proper essential maximal submodule $`M \subsetneq E`$ of an indecomposable injective module $`E`$ is C2 (direct-injective) and not injective. Combined with Kurshan's theorem for QI-rings, this eliminates all non-semisimple QI-rings (such as Cozzens domains) and yields: every C2 right $`R`$-module is injective if and only if $`R`$ is semisimple.
3. **Universal Finitely-Presented Pure-C2 Theorem & Quotient Inheritance** (`fp_is_pureDirectInjective`, `quotient_inheritance_counterexample`):
   - Over **any** ring $`R`$ (dropping the Noetherian hypothesis of Maurya–Das–Alagöz and Pandey–Pandey), every finitely presented left $`R`$-module is pure-direct-injective (pure-C2).
   - For any surjective ring homomorphism $`\pi : R \twoheadrightarrow S`$, equational Cohn purity (P3), pure-C2, and pure-injectivity on $`S`$-modules are invariant under restriction of scalars along $`\pi`$.
4. **Complete Resolution of the Cohn-Purity Question for Commutative Noetherian Rings**:
   - **Artinian non-PIR obstruction* (`artinian_M_is_C2`, `artinian_M_pureC2_not_pureInjective`): Over $`R_k = k[x, y]/(x^2, xy, y^2)`$ (with any separating family of field extensions $`K_n = k[t]/(p_n(t))`$), the direct sum $`M = \bigoplus_{n \in \mathbb{N}} S_n`$ of simple regular Kronecker modules is *C2** (hence **pure-C2*) via the exact two-term square-zero retraction $`r = (U^{-1} - U^{-1} N U^{-1}) \circ \pi_J`$, and *not pure-injective** since the pure inclusion $`\bigoplus_n S_n \hookrightarrow \prod_n S_n`$ does not split.
   - **Complete DVR obstruction* (`dvr_T_not_splits`, `dvr_T_pureC2_not_pureInjective`): Over any complete DVR $`(R, \pi)`$, the torsion submodule $`T = t(E)`$ of the $`\pi`$-adic null-sequence module $`E = \widehat{\bigoplus_{n \ge 1} R/\pi^n R}`$ is fully invariant, $`\pi`$-pure, and non-split in $`E`$, hence pure-quasi-injective (pure-C2) and *not pure-injective**.
   - **Dichotomy assembly** (`complete_local_noetherian_pureC2_obstructions`): Every complete local Noetherian ring over which all pure-C2 modules are pure-injective has $`\dim_k(\mathfrak{m}/\mathfrak{m}^2) \le 1`$ and nilpotent principal maximal ideal, hence is an Artinian principal ideal ring (pure-semisimple).

## Files

- `RelativeDirectInjectivity.lean`: Standalone pure Lean 4 (`v4.36.0`, `Init`-only) formalization.
- `lean-toolchain`: Toolchain pin (`leanprover/lean4:v4.36.0`).
- `verify_all.py`: Portable stdlib-only verification script (banned-token check, algebraic checks, Lean 4 compilation, and axiom audit).
- `REPORT.md`: Detailed technical report including exact scope, proofs, and remaining open directions.

## Running Verification

```bash
python verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543142](https://doi.org/10.5281/zenodo.25543142)
- **Concept DOI (all versions):** [10.5281/zenodo.25543141](https://doi.org/10.5281/zenodo.25543141)
- **Zenodo Record:** https://zenodo.org/record/25543142
