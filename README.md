# Problem 1.7 on the supercritical percolation cluster, in dimension two

[![CI](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/build.yml)
[![Comparator audit](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/comparator.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/comparator.yml)

**This formalization now lives in
[Percolation-Rigidity-Questions](https://github.com/nitromannitol/Percolation-Rigidity-Questions), in
[`RigidityZeroSets`](https://github.com/nitromannitol/Percolation-Rigidity-Questions/tree/main/RigidityZeroSets) and
[`RigidityZeroSetsAudit`](https://github.com/nitromannitol/Percolation-Rigidity-Questions/tree/main/RigidityZeroSetsAudit).**
The statement with every definition is in
[`statements/Problem-1.7-plane.md`](https://github.com/nitromannitol/Percolation-Rigidity-Questions/blob/main/statements/Problem-1.7-plane.md);
the build instructions and further changes are there.

Open each edge of the square lattice `ℤ²` independently with probability `p`, where `p_c(2) < p < 1`. Almost surely there is
exactly one infinite cluster `C∞`. A real function `h` on it is *harmonic* if `Δh(x) = Σ (h(y) − h(x))`, the sum over the
open edges at `x`, vanishes at every site `x`. A set `A` of sites of the cluster has *positive density* if there is `c > 0`
with `|A ∩ B_N| ≥ c |B_N|` for all large `N`, where `B_N` is the set of points of `ℤ²` within Euclidean distance `N` of the
origin.

Problem 1.7 of Bou-Rabee, Cooperman and Dario ([arXiv:2303.04736](https://arxiv.org/abs/2303.04736)) reads: *Let `h` be a
harmonic function on `C∞`. Show that if the set of sites in the cluster where `h` is bounded has positive density, then `h`
is a constant.* **In dimension two the statement that Problem 1.7 asks to prove is false as printed, for every `p` with
`p_c(2) < p < 1`.** Only dimension two is treated here.

**Theorem.** Let `d = 2` and `p_c(2) < p < 1`. Almost surely there is a harmonic `h : C∞ → ℚ` which is not constant, such that
both `{h = 0}` and `{h = 1}` have positive density.

The Lean files stay in this repository, unchanged, as at commit
[`d969aa189050`](https://github.com/nitromannitol/Percolation-Rigidity-Planar/tree/d969aa189050).

The proof follows a text that AI models wrote, [*Harmonic functions on the planar percolation cluster can vanish on a set of
positive density*](https://github.com/nitromannitol/Percolation-Rigidity-Questions/blob/main/paper/zero-sets.pdf), which no person has verified. The Lean code of this library was written
with AI assistance, using models from Anthropic (Claude). No person has yet compared the Lean statements with the printed
problem.

Apache License 2.0; see [`LICENSE`](LICENSE).
