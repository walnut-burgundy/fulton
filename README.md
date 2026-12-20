# fulton

A reading and synthesis repository around William Fulton: intersection theory, Young tableaux, representation theory, symmetric functions, and the geometry that grows out of them.

The work is organized in three passes:

1. **Sources and credit.** One directory per book, paper, or set of notes, with authoritative links, bibliographic data, redistribution status, acknowledgments, and a careful record of the people and works credited by the source.
2. **Source-by-source summaries.** Expository notes written from the sources, kept beside the relevant source record rather than pretending to be part of the original work.
3. **Synthesis.** Top-level notes that are written only after the source-level summaries exist, so the synthesis can be traced back to the literature.

## Sources

- William Fulton, *Intersection Theory*, 2nd ed. — [`sources/fulton-intersection-theory/`](sources/fulton-intersection-theory/)
- William Fulton, *Algebraic Curves: An Introduction to Algebraic Geometry* (author's 2008 electronic edition) — [`sources/fulton-algebraic-curves/`](sources/fulton-algebraic-curves/)
- Bruce E. Sagan, *The Symmetric Group: Representations, Combinatorial Algorithms, and Symmetric Functions*, 2nd ed. — [`sources/sagan-the-symmetric-group-2e/`](sources/sagan-the-symmetric-group-2e/)

## Redistribution rule

A file being easy to find on the web does **not** by itself mean it can be republished here. This repository should mirror a source only when an explicit license, public-domain status, or other clear permission allows redistribution. Otherwise it should link to an author, publisher, DOI, institutional repository, or other legitimate host.

## Credit rule

Credit is intentionally expansive but should also be accurate. Each source directory should distinguish:

- the authors and editors of the source;
- people whom the source itself thanks or credits;
- publishers, institutions, archivists, hosts, and others who made the source available;
- people whose work appears in the source's references or historical discussion.

Being listed because a work is cited is not the same thing as having directly contributed to this repository, and it should not be written as though the person endorsed this project.

## Intersection theory

- [Fulton ↔ Eisenbud–Harris](notes/intersection-theory-eisenbud-harris.md) — reciprocal reading map connecting *Intersection Theory* with Eisenbud's *Commutative Algebra*, *The Geometry of Schemes*, and *3264 and All That*.
- [CNC constraint fibers](notes/cnc-constraint-fibers.md) — doubled arm fiber and reduced AC-head pole, with [source map](sources/fulton-intersection-theory/cnc-source-map.md) and [exact experiments](sources/fulton-intersection-theory/experiments/README.md).
- [Litt's rods and cutter offsets](notes/cnc-linkage-and-offsets.md) — real obstructions, tolerance inequalities, and local versus global offset failures.

## Gromov: source guide and application

- [Sign and Geometric Meaning of Curvature — reading guide](references/mikhail-gromov/sign-and-geometric-meaning-of-curvature.md).
- [Suspension response geometry](references/mikhail-gromov/suspension-response-geometry.md) — original source-linked application distinguishing Jacobians, coordinate acceleration, normal bending, intrinsic curvature, and tolerance-band inverse sensitivity. Cross-linked with ASE, Econometrician in a Box, and Coxeter; not a measured truck calibration or a claim that Gromov analyzed suspensions.
- [Local nearest-curve projection](references/mikhail-gromov/suspension-response-geometry.md#local-projection-in-ithon) implements the second-derivative test and inverse sensitivity in [Ithon](references/mikhail-gromov/nearest_curve.pi), with [reference cases](references/mikhail-gromov/nearest_curve.tsv) for consumers.
