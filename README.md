# Sharp recovery from rank-one energy shifts
Unrefereed preprint, proposed version 1.0.0. Offline source reproduction:
1. Use pre-existing Lean 4.34.1 (commit 5045d0056413266e57c625dcd7c365b10e377c52) and matching Mathlib at d13f23b723b8a846827a245b89c10fc7d3f11612.
2. Export LEAN_BIN (lean/leanchecker directory), MATHLIB_ROOT (matching built Mathlib) and FIXED_ROOT (absolute path to distributed external/).
3. Verify exact installed object hashes with python3 -I -B checks/pins.py, then run python3 -I -B -u replay.py in the unpacked source directory. This rebuilds project and the five fixed-point library sources with the existing dependencies, records signatures and axiom lists and independently replays the Lean kernel, including duplicate-name isolation. It does not install software.
4. The known fixed-point library is https://github.com/harfe/fixed-point-theorems-lean4 at 770940ddf9878cf61952ed53d910b92bca841838, MIT copyright 2026 harfe. Compatibility patch and license supplied; original contributions only proposed CC BY 4.0. No third-party relicensing. 
