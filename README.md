# Mathematics Publications & Formalizations

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--6505--5461-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-6505-5461)

**Author:** [Yizhe Sun](https://orcid.org/0009-0005-6505-5461) (`syzroy@gmail.com`) · **Index:** [`publications.bib`](publications.bib) · [`catalog.json`](catalog.json) · [`HISTORY.md`](HISTORY.md)

Canonical index of published mathematics preprints and their end-to-end Mathlib-closed Lean 4 formalizations. This repository is a lightweight router only: each paper's standalone repository and Zenodo Concept DOI remain its single source of truth for LaTeX sources, compiled PDFs, Lean 4 proofs, FLINT/Arb verification scripts, and multi-kernel CI.

---

## Analytic Number Theory & the Riemann Zeta Function

| Paper | Main Result | Links & Verification |
| :--- | :--- | :--- |
| **[Critical k = 1/2 Negative Moments and Endpoint Large Deviations of ζ(s) Down to the Zero-Spacing Scale Under the Riemann Hypothesis](https://github.com/syz51/rh-critical-khalf-micro-window-mvt)** | Sharp RH-only *k* = 1/2 continuous and multiplicity-weighted discrete negative moments of ζ(1/2 + δ + *it*) across *c*/log *T* ≤ δ ≤ 1/2, closure of the critical κ = 1/2 endpoint Gaussian large-deviation bound, and standalone Rational Montgomery–Vaughan and RH Rational Landau–Gonek mean value theorems (276 Lean files, end-to-end Mathlib-closed). | [PDF](https://github.com/syz51/rh-critical-khalf-micro-window-mvt/blob/main/paper/rh-critical-khalf-micro-window-mvt.pdf) · [Repo](https://github.com/syz51/rh-critical-khalf-micro-window-mvt) · [Audit](https://github.com/syz51/rh-critical-khalf-micro-window-mvt/blob/main/lean/DEPARTURES.md) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990953.svg)](https://doi.org/10.5281/zenodo.24990953)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/rh-critical-khalf-micro-window-mvt/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/rh-critical-khalf-micro-window-mvt/actions/workflows/verify.yml) |
| **[Hard-Gap Gonek–Hejhal Negative Moments and RH-Only Closure of Uncorrelated Block-Phase Pair-Correlation Models](https://github.com/syz51/hardgap-gonek-hejhal-barrier1)** | Sharp all-*k* > 0 Hard-Gap Gonek–Hejhal bounds (Golden-Ratio unitarity), RH-only Tao (2016) Cor. 1.5 shell floor via Matomäki–Radziwiłł, and closure of uncorrelated block-phase pair-correlation models (366 Lean files, end-to-end Mathlib-closed). | [PDF](https://github.com/syz51/hardgap-gonek-hejhal-barrier1/blob/main/paper/hardgap-gonek-hejhal-barrier1.pdf) · [Repo](https://github.com/syz51/hardgap-gonek-hejhal-barrier1) · [Audit](https://github.com/syz51/hardgap-gonek-hejhal-barrier1/blob/main/lean/DEPARTURES.md) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24965521.svg)](https://doi.org/10.5281/zenodo.24965521)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/hardgap-gonek-hejhal-barrier1/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/hardgap-gonek-hejhal-barrier1/actions/workflows/verify.yml) |
| **[A Sharpened Conditional Lower Bound on the Proportion of Distinct Zeros of ζ(s) via Extended Cubic Schur–Horn Majorization](https://github.com/syz51/zeta-distinct-zeros-schur-horn)** | Conditional lower bounds on the proportion of distinct zeros and multiplicity tails of ζ(*s*) from an extended cubic Schur–Horn majorization inequality. | [PDF](https://github.com/syz51/zeta-distinct-zeros-schur-horn/blob/main/paper/zeta-distinct-zeros-schur-horn.pdf) · [Repo](https://github.com/syz51/zeta-distinct-zeros-schur-horn) · [Statements](https://github.com/syz51/zeta-distinct-zeros-schur-horn/blob/main/lean/Statement.lean) · `Lean v4.33.1`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24657737.svg)](https://doi.org/10.5281/zenodo.24657737)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/zeta-distinct-zeros-schur-horn/verify.yml?branch=main&label=multi-kernel%20CI)](https://github.com/syz51/zeta-distinct-zeros-schur-horn/actions/workflows/verify.yml) |

---

## Spectral Theory & Ordinary Differential Equations

| Paper | Main Result | Links & Verification |
| :--- | :--- | :--- |
| **[Commutativity-Free Determinant-Weighted Matrix Sonin–Pólya Bounds for Canonical Systems, Confluent Heun-Type Equations, and Schrödinger Jost Solutions](https://github.com/syz51/matrix-split-dsp-canonical-heun)** | Removes matrix commutativity hypotheses from matrix Sonin–Pólya bounds via a determinant-weighted Lyapunov functional for canonical systems, confluent Heun-type equations, and Schrödinger Jost solutions. | [PDF](https://github.com/syz51/matrix-split-dsp-canonical-heun/blob/main/paper/matrix-split-dsp-canonical-heun.pdf) · [Repo](https://github.com/syz51/matrix-split-dsp-canonical-heun) · [Audit](https://github.com/syz51/matrix-split-dsp-canonical-heun/blob/main/lean/DEPARTURES.md) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24945853.svg)](https://doi.org/10.5281/zenodo.24945853)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/matrix-split-dsp-canonical-heun/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/matrix-split-dsp-canonical-heun/actions/workflows/verify.yml) |
| **[Scalar Split-Potential Dual Sonin–Pólya Theory: Confluent and General Heun Exterior Decay and Two-Sided Shifted Langer–I₀ Gamow Tunneling Bounds](https://github.com/syz51/scalar-split-dsp-heun-gamow)** | Uniform exterior decay envelopes for confluent and general Heun equations and sharp two-sided shifted Langer–*I*₀ Gamow tunneling bounds via split-potential dual Sonin–Pólya functionals. | [PDF](https://github.com/syz51/scalar-split-dsp-heun-gamow/blob/main/paper/scalar-split-dsp-heun-gamow.pdf) · [Repo](https://github.com/syz51/scalar-split-dsp-heun-gamow) · [Audit](https://github.com/syz51/scalar-split-dsp-heun-gamow/blob/main/lean/DEPARTURES.md) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24945381.svg)](https://doi.org/10.5281/zenodo.24945381)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/scalar-split-dsp-heun-gamow/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/scalar-split-dsp-heun-gamow/actions/workflows/verify.yml) |

---

## Operator Theory & Matrix Analysis

| Paper | Main Result | Links & Verification |
| :--- | :--- | :--- |
| **[Certified Tight Bounds on the Backward-Shift Operator Norm on H⁶(𝔻)](https://github.com/syz51/hardy-h6-backward-shift-norm)** | Tight machine-certified two-sided bounds on the backward-shift operator norm on the Hardy space *H*⁶(𝔻) and refutation of inner-minus-constant extremizers. | [PDF](https://github.com/syz51/hardy-h6-backward-shift-norm/blob/main/paper/hardy-h6-backward-shift-norm.pdf) · [Repo](https://github.com/syz51/hardy-h6-backward-shift-norm) · [Audit](https://github.com/syz51/hardy-h6-backward-shift-norm/blob/main/lean/DEPARTURES.md) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000042&version=1) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24857837.svg)](https://doi.org/10.5281/zenodo.24857837)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/hardy-h6-backward-shift-norm/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/hardy-h6-backward-shift-norm/actions/workflows/verify.yml) |
| **[Accretive Matrix Powers, Nilpotent Real-Part Barriers, and Jordan-Split Noncommutative Sum-of-Squares Inequalities](https://github.com/syz51/accretive-matrix-powers-jordan-ncsos)** | Exact Jordan-split NC-SOS certificates for accretive matrix powers alongside a nilpotent real-part barrier and a 23/48 dual impossibility ceiling on the full 13 × 13 complex Gram basis. | [PDF](https://github.com/syz51/accretive-matrix-powers-jordan-ncsos/blob/main/paper/accretive-matrix-powers-jordan-ncsos.pdf) · [Repo](https://github.com/syz51/accretive-matrix-powers-jordan-ncsos) · [Audit](https://github.com/syz51/accretive-matrix-powers-jordan-ncsos/blob/main/lean/DEPARTURES.md) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24947344.svg)](https://doi.org/10.5281/zenodo.24947344)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/accretive-matrix-powers-jordan-ncsos/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/accretive-matrix-powers-jordan-ncsos/actions/workflows/verify.yml) |
| **[Sharp Noncommutative Quartic Matrix Multinomial Bounds and Schatten Sₚ Hermitian Sandwich Majorization](https://github.com/syz51/matrix-multinomial-schatten-majorization)** | Sharp noncommutative quartic matrix multinomial constants (8/9, 13/16, planar *m*-gon law) and universal Ky Fan / Schatten *S*ₚ Hermitian sandwich majorization. | [PDF](https://github.com/syz51/matrix-multinomial-schatten-majorization/blob/main/paper/matrix-multinomial-schatten-majorization.pdf) · [Repo](https://github.com/syz51/matrix-multinomial-schatten-majorization) · [Audit](https://github.com/syz51/matrix-multinomial-schatten-majorization/blob/main/lean/DEPARTURES.md) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24947251.svg)](https://doi.org/10.5281/zenodo.24947251)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/matrix-multinomial-schatten-majorization/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/matrix-multinomial-schatten-majorization/actions/workflows/verify.yml) |
| **[Higher-Order Binomial Majorization: Complete 2×2 Classification and a 3×3 Positive Definite Obstruction to Zhang's Decomposition Template](https://github.com/syz51/zhang-binomial-majorization-obstruction)** | Complete 2 × 2 classification of higher-order binomial matrix majorization and an explicit 3 × 3 positive definite obstruction to Zhang's decomposition template. | [PDF](https://github.com/syz51/zhang-binomial-majorization-obstruction/blob/main/paper/zhang-binomial-majorization-obstruction.pdf) · [Repo](https://github.com/syz51/zhang-binomial-majorization-obstruction) · [Audit](https://github.com/syz51/zhang-binomial-majorization-obstruction/blob/main/lean/DEPARTURES.md) · `Lean v4.36.0`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24947323.svg)](https://doi.org/10.5281/zenodo.24947323)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/zhang-binomial-majorization-obstruction/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/zhang-binomial-majorization-obstruction/actions/workflows/verify.yml) |

---

## p-Adic Geometry & Combinatorics

| Paper | Main Result | Links & Verification |
| :--- | :--- | :--- |
| **[A Three-Regime Trichotomy for p-Adic Equiangular Lines and a Universal Harmonic Gerzon Bound](https://github.com/syz51/padic-equiangular-lines-gerzon)** | Sharp three-regime trichotomy governing *p*-adic equiangular line systems together with a universal harmonic Gerzon upper bound. | [PDF](https://github.com/syz51/padic-equiangular-lines-gerzon/blob/main/paper/padic-equiangular-lines-gerzon.pdf) · [Repo](https://github.com/syz51/padic-equiangular-lines-gerzon) · [Audit](https://github.com/syz51/padic-equiangular-lines-gerzon/blob/main/lean/DEPARTURES.md) · `Lean v4.33.1`<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24754215.svg)](https://doi.org/10.5281/zenodo.24754215)<br>[![CI](https://img.shields.io/github/actions/workflow/status/syz51/padic-equiangular-lines-gerzon/verify.yml?branch=main&label=5-kernel%20CI)](https://github.com/syz51/padic-equiangular-lines-gerzon/actions/workflows/verify.yml) |

---

## Quick Local Verification

Every paper repository is self-contained and auditable locally with [`elan`](https://github.com/leanprover/elan) and [`uv`](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/syz51/<paper-slug>
cd <paper-slug>/lean
lake exe cache get && lake build --wfail
# Inspect exact theorem statements and scope audit:
#   lean/Statement*.lean, lean/Headline.lean, lean/DEPARTURES.md
# Re-run high-precision FLINT/Arb & exact symbolic checks:
cd .. && uv run python scripts/verify_flint.py
```

Full 5-kernel, 3-language cross-checking (`lake comparator` + Rust `nanoda_bin` + Aeneas-verified Rust `con-ron` + Lean `con-leche` + Lean `lean4lean --fresh`) runs publicly in each repository's `.github/workflows/verify.yml`.

---

## Archival Umbrella Preprints

Two earlier multi-part preprints were subsequently split into focused single-venue papers for journal submission. Their archival repositories, Zenodo DOIs, and Palomar Registry records remain preserved and linked via DataCite `isSourceOf` metadata; **please cite the focused companion papers above for new work**.

| Archival Preprint | Superseded By | Archival Links |
| :--- | :--- | :--- |
| [Split-Potential Dual Sonin–Pólya Theory, Matrix Canonical Systems, General Heun Uniformization, and Two-Sided Shifted Langer–I₀ Gamow Tunneling Bounds](https://github.com/syz51/split-dual-sonin-polya-heun) | [`scalar-split-dsp-heun-gamow`](https://github.com/syz51/scalar-split-dsp-heun-gamow) & [`matrix-split-dsp-canonical-heun`](https://github.com/syz51/matrix-split-dsp-canonical-heun) | [Zenodo `24867611`](https://doi.org/10.5281/zenodo.24867611) · [Palomar `000071`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000071&version=1) |
| [Noncommutative Matrix Multinomial Bounds, Spectral Majorization, and Exact Jordan-Split Sum-of-Squares Inequalities](https://github.com/syz51/matrix-multinomial-majorization-ncsos) | [`matrix-multinomial-schatten-majorization`](https://github.com/syz51/matrix-multinomial-schatten-majorization), [`zhang-binomial-majorization-obstruction`](https://github.com/syz51/zhang-binomial-majorization-obstruction) & [`accretive-matrix-powers-jordan-ncsos`](https://github.com/syz51/accretive-matrix-powers-jordan-ncsos) | [Zenodo `24864983`](https://doi.org/10.5281/zenodo.24864983) · [Palomar `000007`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000007&version=1) |

---

## Verification Standard & Authorship Transparency

- **Multi-kernel Lean 4 verification:** Every paper above ships with a zero-`sorry`, zero-custom-axiom Lean 4 formalization compiled directly against Mathlib (zero unproved external axioms or megatheorems) and checked in public CI by independent typecheckers (`leanprover/comparator` inside `bwrap` with Rust `nanoda_bin`, plus Rust `con-ron`, Lean `con-leche`, and Lean `lean4lean --fresh` on all 5-kernel releases), alongside high-precision FLINT/Arb and exact symbolic scripts (`scripts/verify_flint.py`).
- **Transparency disclosure:** The author conceived the overarching research program, designed and engineered the automated research, formal-audit, and multi-kernel verification workflow, chose the research direction and publication scope, directed the AI agents, and takes sole responsibility for each release and its verification pipeline. Large-language-model agents carried out the mathematical derivations, literature checks, Lean 4 formalizations, Python/FLINT scripts, LaTeX drafting, and isolated adversarial referee audits; mathematical soundness rests on end-to-end machine verification of every numbered result directly from standard Mathlib definitions across independent Lean 4 kernels, auditable in each repository's `lean/Statement*.lean`, `lean/Headline.lean`, and `lean/DEPARTURES.md` files.
