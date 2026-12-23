# Notes for contributors

## The libraries

The proof rests on four Lean libraries, which Lake fetches from GitHub.

| Library | Commit |
|---|---|
| [Percolation-Rigidity](https://github.com/nitromannitol/Percolation-Rigidity), a formalization of [BCD] | `bd2cb8821ce8e6b94c7efba1405c3bbc90e1822b` |
| [Percolation-Cluster-Homogenization](https://github.com/nitromannitol/Percolation-Cluster-Homogenization), a formalization of [AD] | `8ca9642993d5c973521dd67bd441cf3bbee00f1f` |
| [Lattice-Probability](https://github.com/nitromannitol/Lattice-Probability), percolation and probability on lattices | `7512f4fbbc3e3d3ecf3e1af8a450ca7f4f082069` |
| [stationary-harmonic-lean](https://github.com/nitromannitol/stationary-harmonic-lean), Apache License 2.0 | `c270326da5623d4fd6b21f8691adde3d8334025e` |

The first three prove the facts about percolation that are used here: squares are well connected with high probability
(Proposition 2.3 of [BCD]), the density of the infinite cluster concentrates (Proposition A.1 of [DG]), and the infinite
cluster is unique. The proof also uses a crossing estimate of Kesten type, which needs `p_c(2) = 1/2`. The fourth library
gives the planar counting bound `planar_bipartite_bound`, which follows from Euler's formula: take `n ≥ 3` disjoint, finite, nonempty,
connected sets of sites of `ℤ²`, divided into two classes; then at most `2n − 4` pairs of sets from different classes contain
neighbouring sites.

Percolation-Rigidity asks for an older commit of Percolation-Cluster-Homogenization. This project uses the commit above for
both. The modules of Percolation-Rigidity which are needed here build against it; the whole of Percolation-Rigidity has not
been built against it.

The references [BCD], [AD] and [DG] are listed in the README.
