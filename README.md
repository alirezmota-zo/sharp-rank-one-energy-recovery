# Sharp recovery from noisy rank-one energy shifts and moments

**Ali Reza Motavalli (independent researcher)** · Unrefereed preprint · v2.0.0 · 24 December 2026

[Read the paper (PDF)](SharpRecovery.pdf) · [Complete source and verification archive](SharpRecovery-source-and-checks.zip)

Finite nonlinear rank-one energy-shift probes and noisy moments determine a sparse positive spectral measure with two distinct sharp noise exponents. The revised preprint gives sharp mass-dependent stability without site separation, bounded-Lipschitz and Wasserstein recovery rates, adaptation to separated groups, minimax rates in a specified Gaussian coordinate experiment, local invertibility, and a rational three-site global enclosure certificate. The manuscript distinguishes the original-source mass regime, known-mass conditioning, and compatible lower-bound witness classes. Practical algorithm complexity and detector calibration are not claimed.

## Machine verification and reproducibility
The source archive contains 338 Lean 4.34.1 modules pinned to Mathlib, with strict compilation and native kernel replay evidence: 319 in a fresh source-only build (no failures or blocked modules), 16 in a separate extension build, and three direct normalization checks. Section 9 identifies the declarations, mathematical scope and limitations. The proof archive also gives exact rational scripts and SHA-256 hashes. The complete two-site branching run and the sub-Gaussian extension are not separate Lean theorems. These checks are not peer review or proof of historical priority.

The manuscript has been extended substantially beyond v1.0.0; the earlier tag is retained. Reproduce from the archive README; the public TeX sources are in `manuscript/`. The manuscript records the author and AI contributions. Relevant prior work is cited in section 8; no equivalent split-noise theorem was located by the targeted search, whose limitations are recorded in [ORIGINALITY.md](ORIGINALITY.md).

## Citation and license
Please cite the versioned release, not the mutable `main` branch. See `CITATION.cff`. Original research material is CC BY 4.0; the five vendored FixedPointTheorems files remain MIT (copyright 2026 harfe), with license, provenance and compatibility patch inside the archive. The historical `LICENSE.md` is retained unchanged. No rights not held are granted.
