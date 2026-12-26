# Sharp recovery from noisy rank-one energy shifts and moments

**Revision of 26 December 2026.** The byline, dedication and contribution statement have been standardized. The statements, assumptions and proof arguments are unchanged.

**Ali Reza Motavalli (independent researcher)** · Unrefereed preprint · Current manuscript · 26 December 2026

[Read the paper (PDF)](SharpRecovery.pdf) · [Complete source and verification archive](SharpRecovery-source-and-checks.zip)

Finite nonlinear rank-one energy-shift probes and noisy moments determine a sparse positive spectral measure with two distinct sharp noise exponents. The revised preprint gives sharp mass-dependent stability without site separation, bounded-Lipschitz and Wasserstein recovery rates, adaptation to separated groups, minimax rates in a specified Gaussian coordinate experiment, local invertibility, and a rational three-site global enclosure certificate. The manuscript distinguishes the original-source mass regime, known-mass conditioning, and compatible lower-bound witness classes. Practical algorithm complexity and detector calibration are not claimed.

## Machine verification and reproducibility
The source archive contains 347 Lean 4.34.1 modules pinned to Mathlib, with strict compilation and native kernel replay evidence: 319 in a fresh source-only build (no failures or blocked modules), 16 in a separate extension build, three direct normalization checks, and nine additional modules in a fresh source-only closure. Section 9 identifies the declarations, mathematical scope and limitations. The proof archive also gives exact rational scripts and SHA-256 hashes. The nine latest modules prove the actual uniform sub-Gaussian upper risk (arbitrary coordinate dependence) and a stronger exact two-site enclosure, radius 9/1000 for the original unperturbed data. The legacy branching execution itself remains unformalized, but its mathematical conclusion is independently checked. These checks are not peer review.

This manuscript strengthens the verification record of the earlier release. Historical GitHub tags remain unchanged. Reproduce from the archive README; the public TeX sources are in `manuscript/`. The manuscript records the author and AI contributions. Relevant prior work is cited in section 8.

## Citation and license
Please cite the commit of the manuscript you use, or the historical versioned release if citing that earlier manuscript. See `CITATION.cff`. Original research material is CC BY 4.0; the five vendored FixedPointTheorems files remain MIT (copyright 2026 harfe), with license, provenance and compatibility patch inside the archive. The historical `LICENSE.md` is retained unchanged. No rights not held are granted.

## Revision record

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies.

OpenAI Codex assisted with the citation review, editing and typesetting of this revision. The [revision record](REVISION-2026-12-26.md) distinguishes these edits from the earlier proof checks. The original contribution disclosures remain in the manuscripts.
