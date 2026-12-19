<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Asymptotic coefficients and structure for caterpillar twins

Let (f(n)) be the largest number of edges per copy guaranteed for a
pair of edge-disjoint, isomorphic, connected subtrees in an (n)-vertex
caterpillar. The copies may share vertices. The [previous package](../regs-caterpillar-twins/)
proves matching order of growth. This supplement formalizes these
refinements from the [existing preprint](https://github.com/YOUTH368/tempo2/blob/95e90a2e332db7735efac0b1f3927e91efdf8f6f/results/manuscripts/trees/preprint.pdf):

- [TreesLimits.lean](TreesLimits.lean): the liminf of
  (f(n)/n^{2/3}) is at least (2^{-2/3}); the limsup is at most
  (3/2). It neither proves convergence nor identifies the sharp
  asymptotic coefficient.
- [TreesReal.lean](TreesReal.lean): if the largest twins have at most
  (C n^{2/3}) edges per copy, where (C\ge 1) and (n^{1/3}\ge 16C),
  heavy spine vertices carry at least (n/4) leaves. Their number is
  bounded above and below by constant multiples of (n^{1/3}) for
  fixed (C), and each sum of positions has at most (128C^3)
  distinct-pair representations.
- [TreesExtremal.lean](TreesExtremal.lean) connects the extremal function
  to all finite caterpillar hosts; [PaperTrees.lean](PaperTrees.lean)
  records finite reflection and ruler bounds and the order corollary.

The [original REGS problem](https://dwest.web.illinois.edu/regs/isomsub.html)
concerns connected subgraphs, and the
[2012 results](https://dwest.web.illinois.edu/regs/12results.html)
record earlier bounds with logarithmic factors. The upper-bound
construction uses a Ruzsa distinct-difference set and a prime-number
input. The near-extremal result is a necessary condition, not a
classification of all extremizers.

## Verify

The nineteen added source modules retain the exact bytes from
[`tempo2` commit `95e90a2`](https://github.com/YOUTH368/tempo2/tree/95e90a2e332db7735efac0b1f3927e91efdf8f6f/results/manuscripts/audit).
The original `REGSCaterpillarTwins.lean` is reused unchanged.
A fresh independent strict build passed in Lean 4.33.1 with Mathlib
`0df444a360eaa60ab8c11dca51a86af692955474`; the main theorem
dependencies use only the standard axioms. This is not journal review.

```sh
(cd regs-caterpillar-twins && lake update && lake exe cache get)
sh asymptotic-refinements/replay.sh
```

The [`vendor-pnt`](vendor-pnt/) modules are adapted from the
[PrimeNumberTheoremAnd contributors](https://github.com/AlexKontorovich/PrimeNumberTheoremAnd/tree/55270df807213fc3584523d09e0311d7dc073ff5).
They retain their attribution, modification notices and
[Apache-2.0 license](vendor-pnt/PNT-LICENSE.txt); they are not relicensed.
Other Lean sources: [MIT](../regs-caterpillar-twins/LICENSE). This README:
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). AI assistance
was used in proof development, writing, and the Lean formalization.
