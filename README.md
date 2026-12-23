# Problem 1.7 on the supercritical percolation cluster, in dimension two

[![CI](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/build.yml)
[![Comparator audit](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/comparator.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/comparator.yml)

A formalization in Lean 4 with Mathlib. Author: Ahmed Bou-Rabee.

Problem 1.7 of Bou-Rabee, Cooperman and Dario [BCD] reads: *Let `h` be a harmonic function on `C∞`. Show that if the set of
sites in the cluster where `h` is bounded has positive density, then `h` is a constant.* Here `C∞` is the infinite
percolation cluster, and the claim is meant almost surely. **In dimension two the statement is false.** Only dimension two
is treated here.

## Setting

Open each edge of the square lattice `ℤ²` independently with probability `p`, where `p_c(2) < p < 1`. Almost surely there is
exactly one infinite cluster `C∞`. A real function `h` on it is *harmonic* if `Δh(x) = Σ (h(y) − h(x))`, the sum over the
open edges at `x`, vanishes at every site `x`. A set `A` of sites of the cluster has *positive density* if there is `c > 0`
with `|A ∩ B_N| ≥ c |B_N|` for all large `N`, where `B_N` is the set of points of `ℤ²` within Euclidean distance `N` of the
origin.

## The counterexample

**Theorem.** Let `p_c(2) < p < 1`. Almost surely there is a harmonic `h : C∞ → ℚ` which is not constant, such that both
`{h = 0}` and `{h = 1}` have positive density.

So `h` is bounded on a set of positive density and is not constant. The reason is that the values of a harmonic function can
be chosen freely on a sequence of separated squares, far out and large. Choosing `0` and `1` alternately gives both sets
positive density.

## The values that can be prescribed

For `a > 0` let `I_j = {x ∈ ℤ² : |x − (2^j, 0)|_∞ ≤ ⌊a 2^j⌋}`, the square of radius `⌊a 2^j⌋` about `(2^j, 0)`, and let `j₀`
be the least `j` with `⌊a 2^j⌋ ≥ 2`.

**Theorem.** Let `p_c(2) < p < 1`. There is `a ∈ (0, 1/32)`, depending only on `p`, such that for almost every configuration
there is `J ≥ j₀` with the following property. For every real sequence `(c_j)` there is a harmonic `h : C∞ → ℝ` such that

* `h = 0` on `C∞ ∩ I_j` for every `j₀ ≤ j < J`,
* `h = c_j` on `C∞ ∩ I_j` for every `j ≥ J`,
* if `c_j` is rational for every `j ≥ J`, then `h` takes only rational values.

## A limit to the counterexample

**Theorem.** Let `p_c(2) < p < 1`. There is `c > 0`, depending only on `p`, such that almost surely, for every harmonic
`h : C∞ → ℝ` which is not identically zero, `|{h ≠ 0} ∩ B_N| ≥ c |B_N|` for all large `N`.

## The theorems in Lean

The statements are in [`RigidityZeroSets/Statements.lean`](RigidityZeroSets/Statements.lean). One theorem,
`planarProblem17Result_holds : PlanarProblem17Result` in
[`RigidityZeroSets/Final.lean`](RigidityZeroSets/Final.lean), proves all of them for every `p_c(2) < p < 1`.

| Result | Lean statement |
|---|---|
| The counterexample | `TwoLevelSets` |
| Problem 1.7 fails in dimension two | `¬ PrintedProblemPlanar` |
| The values that can be prescribed | `Interpolation` |
| A limit to the counterexample | `NonzeroDensity` |

To read the statements:

- "Bounded on a set of positive density" means that for some `M` the set `{|h| ≤ M}` has positive density.
- The density is measured against all of `B_N`. A set with positive density in this sense also has a positive share of the
  cluster in `B_N`.
- `¬ PrintedProblemPlanar` alone says that the property does not hold almost surely. `TwoLevelSets` says more: almost surely
  there is a counterexample.
- The comments in the Lean files number theorems 1.1 to 1.3. These are not theorem numbers of [BCD].

[`FINAL-STATEMENT.md`](FINAL-STATEMENT.md) lists every definition that the closing statement uses.

## Not covered

Nothing is claimed about Problem 1.7 in dimensions `d ≥ 3`.

## Checking the proofs

Nothing from the literature is assumed. The facts about percolation and planar graphs which are used, among them results of [BCD]
and [DG], are proved in Lean libraries that Lake fetches; [`CONTRIBUTING.md`](CONTRIBUTING.md) lists them. The proofs contain no `sorry` and use only the
axioms `propext`, `Classical.choice` and `Quot.sound`.

[`RigidityZeroSetsAudit/`](RigidityZeroSetsAudit/) states the closing theorem again with nothing but Mathlib, for
[leanprover/comparator](https://github.com/leanprover/comparator). To check what is claimed, it is enough to read the two
files in `Vocabulary/` and `Challenge.lean` there.

## Building

Lean `v4.32.0`, Mathlib `81a5d257c8e410db227a6665ed08f64fea08e997`.

```bash
lake exe cache get                                 # prebuilt Mathlib
lake build                                         # the library, with the modules of the other libraries that it uses
python3 -I scripts/forbidden.py RigidityZeroSets   # no sorry, axiom, native_decide or unsafe
python3 -I scripts/check_axioms.py                 # every theorem uses only the three standard axioms
```

## How this was made

The proof follows a manuscript that was generated by AI models and is not posted. The Lean code of this library was written
with AI assistance, using models from Anthropic (Claude). No person has yet compared the Lean statements with the printed
problem.

## References

- [BCD] Ahmed Bou-Rabee, William Cooperman and Paul Dario, *Rigidity of harmonic functions on the supercritical
  percolation cluster*, Transactions of the American Mathematical Society 378(6) (2025), 3823–3896,
  [arXiv:2303.04736](https://arxiv.org/abs/2303.04736), [doi:10.1090/tran/9264](https://doi.org/10.1090/tran/9264).
- [AD] Scott Armstrong and Paul Dario, *Elliptic regularity and quantitative homogenization on percolation clusters*,
  Communications on Pure and Applied Mathematics 71(9) (2018), 1717–1849,
  [arXiv:1609.09431](https://arxiv.org/abs/1609.09431), [doi:10.1002/cpa.21726](https://doi.org/10.1002/cpa.21726).
- [DG] Paul Dario and Chenlin Gu, *Quantitative homogenization of the parabolic and elliptic Green's functions on
  percolation clusters*, Annals of Probability 49(2) (2021), 556–636.

## License

Apache License 2.0; see [`LICENSE`](LICENSE).
