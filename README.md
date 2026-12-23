# Problem 1.7 on the supercritical percolation cluster, in dimension two

[![CI](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/build.yml)
[![Comparator audit](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/comparator.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Percolation-Rigidity-Planar/actions/workflows/comparator.yml)

A formalization in Lean 4 with Mathlib. Author: Ahmed Bou-Rabee.

Problem 1.7 of Bou-Rabee, Cooperman and Dario [BCD] asks to show that, almost surely, a harmonic function on the
infinite percolation cluster is constant if it stays bounded on a set of positive density. **Only dimension two is
treated here, and in dimension two the printed statement is false.**

## Setting

Open each edge of the square lattice `ℤ²` independently with probability `p`, where `p_c(2) < p < 1`; by Kesten's
theorem `p_c(2) = 1/2`. The statements do not depend on this value; the proof does use it, through a crossing estimate
from the libraries. Almost surely there is exactly one infinite cluster. A real function `h` on it is *harmonic* if
`Δh(x) = Σ (h(y) − h(x))`, the sum over the open edges at `x`, vanishes at every site `x`. A set `A` of sites of the
cluster has *positive density* if there is `c > 0` with `|A ∩ B_N| ≥ c |B_N|` for all large `N`, where `B_N` is the set
of points of `ℤ²` within Euclidean distance `N` of the origin.

## Theorem

1. **Prescribed constants.** Let `I_j` be the square of radius `⌊a 2^j⌋` (in the maximum norm) about `(2^j, 0)`. There
   are `a ∈ (0, 1/32)`, depending only on `p`, and a first index `j₀`, the least `j` with `⌊a 2^j⌋ ≥ 2`, with this
   property. For almost every configuration one can find `J ≥ j₀` such that for each real sequence `(c_j)` some harmonic
   `h` equals `c_j` on the cluster in `I_j` for all `j ≥ J` and is zero on the cluster in `I_j` for `j₀ ≤ j < J`. If
   the `c_j` with `j ≥ J` are rational, `h` takes only rational values.
2. **The counterexample.** Almost surely there is a harmonic function with rational values which is not constant and
   for which both `{h = 0}` and `{h = 1}` have positive density.
3. **A limit to it.** There is `c > 0`, depending only on `p`, such that almost surely `{h ≠ 0}` takes at least the
   share `c` of every large `B_N`, for every harmonic `h` which is not identically zero.
4. Consequently the property that Problem 1.7 asks to prove fails in dimension two.

## What is proved

The statements are in [`RigidityZeroSets/Statements.lean`](RigidityZeroSets/Statements.lean), and the closing theorem
is `planarProblem17Result_holds : PlanarProblem17Result` in
[`RigidityZeroSets/Final.lean`](RigidityZeroSets/Final.lean). Its only hypotheses are `p_c(2) < p < 1`; nothing from
the literature is assumed. It uses only the axioms `propext`, `Classical.choice` and `Quot.sound`.
[`FINAL-STATEMENT.md`](FINAL-STATEMENT.md) lists every definition that the statement uses.

| Statement | Content |
|---|---|
| `Interpolation` | part 1 |
| `TwoLevelSets` | part 2 |
| `NonzeroDensity` | part 3 |
| `¬ PrintedProblemPlanar` | part 4 |

Theorem numbers in the comments of the Lean files belong to this project; they are not the theorem numbers of [BCD].

**How the problem is read.** "Bounded on a set of positive density" means that for some `M` the set `{|h| ≤ M}` has
positive density. The density is measured against all of `B_N`; a set with positive density in this sense also has a
positive share of the cluster in `B_N`. The formula `¬ PrintedProblemPlanar` alone says that the property does not
hold almost surely; part 2 says more, that a counterexample exists almost surely.

**Not claimed.** This library treats only the planar case of Problem 1.7. Nothing is claimed about the problem in
dimensions `d ≥ 3`.

## The libraries

The proof rests on four Lean libraries, which Lake fetches from GitHub.

| Library | Commit |
|---|---|
| [Percolation-Rigidity](https://github.com/nitromannitol/Percolation-Rigidity), a formalization of [BCD] | `bd2cb8821ce8e6b94c7efba1405c3bbc90e1822b` |
| [Percolation-Cluster-Homogenization](https://github.com/nitromannitol/Percolation-Cluster-Homogenization), a formalization of [AD] | `8ca9642993d5c973521dd67bd441cf3bbee00f1f` |
| [Lattice-Probability](https://github.com/nitromannitol/Lattice-Probability), percolation and probability on lattices | `7512f4fbbc3e3d3ecf3e1af8a450ca7f4f082069` |
| [stationary-harmonic-lean](https://github.com/nitromannitol/stationary-harmonic-lean), Apache License 2.0 | `c270326da5623d4fd6b21f8691adde3d8334025e` |

The first three prove the facts about percolation that are used here: squares are well-connected with high probability
(Proposition 2.3 of [BCD]), the density of the infinite cluster concentrates (Proposition A.1 of [DG]), and the
infinite cluster is unique. The fourth gives the planar counting bound `planar_bipartite_bound`, which follows from
Euler's formula: take `n ≥ 3` disjoint connected sets of sites of `ℤ²`, divided into two classes; then at most
`2n − 4` pairs of sets from different classes contain neighbouring sites.

Percolation-Rigidity asks for an older commit of Percolation-Cluster-Homogenization. This project uses the commit above
for both. The modules of Percolation-Rigidity which are needed here build against it; the whole of Percolation-Rigidity
has not been built against it.

## Checking the proofs

```bash
lake exe cache get                                 # prebuilt Mathlib
lake build                                         # the library, with the modules of the four libraries that it uses
python3 -I scripts/forbidden.py RigidityZeroSets   # no sorry, axiom, native_decide or unsafe
python3 -I scripts/check_axioms.py                 # every theorem uses only the three standard axioms
```

[`RigidityZeroSetsAudit/`](RigidityZeroSetsAudit/) states the closing theorem again with nothing but Mathlib, for
[leanprover/comparator](https://github.com/leanprover/comparator). To check what is claimed, it is enough to read
the two files in `Vocabulary/` and `Challenge.lean` there.

Versions: Lean `v4.32.0`, Mathlib `81a5d257c8e410db227a6665ed08f64fea08e997`, and the four commits above.

## How this was made

The proof follows a manuscript that was generated by AI models and is not posted.
The Lean code of this library was written with AI assistance, using models from Anthropic (Claude).
No person has yet compared the Lean statements with the printed problem.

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
