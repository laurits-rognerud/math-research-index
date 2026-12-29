# Mathematical research index

**Updated 29 December 2026** · Lean proofs, mathematical manuscripts and notes, finite witnesses and merged Lean contributions. Several papers address the same question.

[Convex geometry](#convex-geometry) · [Spectral geometry](#spectral-geometry) · [Apéry and Legendre rows](#apéry-and-legendre-rows) · [Graphs and geometry](#graph-theory-and-discrete-geometry) · [Progressions](#arithmetic-progressions) · [Unitary perfect numbers](#unitary-perfect-numbers) · [OEIS](#oeis-notes) · [Lean](#lean-contributions)

These AI-generated notes were prepared in sessions directed by Laurits Nitter Rognerud. These drafts are unrefereed. The programs check specific claims or finite cases. See the linked repositories for scope, dependencies, corrections and credits.

[Original Apéry collection](https://github.com/laurits-rognerud/bala-apery-supercongruences) · [Legendre towers](https://github.com/laurits-rognerud/legendre-towers) · [Original OEIS collection](https://github.com/laurits-rognerud/oeis-conjecture-notes)

Individual repositories retain links to the original postings. Moving a paper here does not change its date or establish priority.

## Convex geometry

**[Steiner’s icosahedral conjecture in Lean](https://github.com/laurits-rognerud/steiner-icosahedron)** · [Release v1.0.0](https://github.com/laurits-rognerud/steiner-icosahedron/releases/tag/v1.0.0) · 26 December 2026

At fixed positive surface area, the regular icosahedron uniquely maximizes volume up to isometry among compact convex sets in three dimensions with at most twelve extreme points. The proof also gives the fixed-volume minimum. The competitor class is defined by the number of extreme points. A bound on the number of faces alone gives a different problem.

[Four-page guide](https://github.com/laurits-rognerud/steiner-icosahedron/blob/v1.0.0/docs/Steiner-Twelve-Guide.pdf) · [Standalone statement](https://github.com/laurits-rognerud/steiner-icosahedron/blob/v1.0.0/proof/HistoricQuestion.lean) · [Lean proof](https://github.com/laurits-rognerud/steiner-icosahedron/blob/v1.0.0/proof/HistoricAnswer.lean) · [Rebuild record](https://github.com/laurits-rognerud/steiner-icosahedron/blob/v1.0.0/verification/Steiner-Rebuild-Check.txt) · [Proof export](https://github.com/laurits-rognerud/steiner-icosahedron/releases/download/v1.0.0/Steiner-Proof-Export.zip)

The source rebuild reproduced both export hashes. The recorded checks used Lean 4.35.0 and Nanoda 0.4.19. The AI-generated, human-directed proof is unrefereed.

## Apéry and Legendre rows

**26 December · External numerical check.** In [issue #124](https://github.com/rbajaj5/a183068-supercongruence/issues/124#issuecomment-8086481132), rbajaj5 reported using Codex to recompute the four coordinates from the binomial sums through $5^4$ and $7^3$. The values agreed, including the exceptional scalar $1750$ at $p=5$, $r=1$. The check covers those cases only. The [updated account of the reduction](https://github.com/rbajaj5/a183068-supercongruence/blob/main/related-results/AperyRankOneDefectPacket.md#7-later-work) links both notes and the earlier proofs.

The first-proof claim for Bala’s twelve Apéry congruences was withdrawn. Read the [priority correction](https://github.com/laurits-rognerud/bala-apery-supercongruences#priority). For the higher Legendre towers, start with the [separate paper](https://github.com/laurits-rognerud/legendre-towers) and its discussion of the prime 5.

| Topic | Paper and supporting files |
| :--- | :--- |
| [Bala’s twelve Apéry congruences · higher levels](https://github.com/laurits-rognerud/bala-apery-supercongruences) | [PDF](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/apery_adjacent_defects.pdf) · [TeX](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/apery_adjacent_defects.tex) · [Defects](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/check_apery_defects.py) · [Vector](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/check_vector.py) · [Independent](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/independent_check.py) |
| [Bala’s twelve Apéry congruences · prime level](https://github.com/laurits-rognerud/bala-apery-supercongruences) | [PDF](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/prime_level.pdf) · [TeX](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/prime_level.tex) · [Checks](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/check_prime_level.py) |
| [Four adjacent Apéry numbers at powers of three](https://github.com/laurits-rognerud/bala-apery-supercongruences) | [PDF](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/apery_three.pdf) · [TeX](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/apery_three.tex) · [Checks](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/check_apery_three.py) |
| [Legendre rows and diagonals](https://github.com/laurits-rognerud/legendre-row-scaling) | [PDF](https://github.com/laurits-rognerud/legendre-row-scaling/blob/main/bala_supercongruences.pdf) · [TeX](https://github.com/laurits-rognerud/legendre-row-scaling/blob/main/bala_supercongruences.tex) · [Checks](https://github.com/laurits-rognerud/legendre-row-scaling/blob/main/check_bala.py) |
| [Higher Legendre towers · full precision](https://github.com/laurits-rognerud/legendre-towers) | [PDF](https://github.com/laurits-rognerud/legendre-towers/blob/main/legendre_towers.pdf) · [TeX](https://github.com/laurits-rognerud/legendre-towers/blob/main/legendre_towers.tex) · [Checks](https://github.com/laurits-rognerud/legendre-towers/blob/main/check_legendre_towers.py) |
| [Leading defect in higher towers · preliminary note](https://github.com/laurits-rognerud/bala-apery-supercongruences) | [PDF](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/bala_higher_levels.pdf) · [TeX](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/main/legendre-and-apery/bala_higher_levels.tex) |

## Spectral geometry

**29 December · Sharp nonnegative coefficient region for clamped parallelotopes.** [Start here](https://github.com/laurits-rognerud/clamped-rectangles/tree/1ab73c7b90469130e528a2a05eddf467db5e94f9/generalizations/sharp-region) · [22-page preprint](https://github.com/laurits-rognerud/clamped-rectangles/blob/1ab73c7b90469130e528a2a05eddf467db5e94f9/generalizations/sharp-region/Sharp-region.pdf) · [Complete reproduction ZIP](https://github.com/laurits-rognerud/clamped-rectangles/blob/1ab73c7b90469130e528a2a05eddf467db5e94f9/generalizations/sharp-region/Clamped-sharp-region-public.zip). For arbitrary affine images in every dimension n ≥ 3, the exact nonnegative trace–variance coefficient region, necessity, sufficiency, cube-only equality and sharpness are proved in Lean. Independent source rebuild: 558 modules, 8,386 declarations, 18 named endpoints, all recorded object hashes reproduced, standard axioms only. This formalizes the theorem separately from the analytical argument. [Dated priority and related work](https://github.com/laurits-rognerud/clamped-rectangles/blob/1ab73c7b90469130e528a2a05eddf467db5e94f9/generalizations/sharp-region/PRIORITY.txt) explicitly credits Blake Stone's concurrent box-only result and distinguishes the scope. AI-generated work; no human peer review or worldwide priority claim.

**28 December · Clamped-plate generalizations: complete sharp theorem.** [Start here](https://github.com/laurits-rognerud/clamped-rectangles/tree/72e802967642734a13ee4e44de5c20c35b0db78f/generalizations) · [Dated priority and related work](https://github.com/laurits-rognerud/clamped-rectangles/blob/72e802967642734a13ee4e44de5c20c35b0db78f/generalizations/PRIORITY.md). The full sharp affine trace inequality for arbitrary parallelotopes, including arbitrary shear and all positive dimensions, is now proved in Lean, with equality exactly for cubes and the optimal beam coefficient in every dimension ≥ 2. The final combined replay records 7,203 declarations, 456 modules and 1,024 named axiom checks, with only the standard axioms. The previous proof of orthogonal-box and planar-parallelogram minimality and the intermediate arbitrary-shear results remain available. Distinct stronger side-balancing, planar anisotropy, tension/product and asymptotic drafts are not all covered by the new proof.

[Nine-page proof guide](https://github.com/laurits-rognerud/clamped-rectangles/blob/72e802967642734a13ee4e44de5c20c35b0db78f/generalizations/reading/clamped-proof-guide.pdf) · [Complete sharp Lean project and final logs](https://github.com/laurits-rognerud/clamped-rectangles/blob/72e802967642734a13ee4e44de5c20c35b0db78f/generalizations/packages/formal-sharp-parallelotopes.zip) · [Exact scalar-beam statement](https://github.com/laurits-rognerud/clamped-rectangles/blob/72e802967642734a13ee4e44de5c20c35b0db78f/generalizations/formal-statements/ScalarBeam.lean) · [Earlier three-page proof](https://github.com/laurits-rognerud/clamped-rectangles/blob/72e802967642734a13ee4e44de5c20c35b0db78f/generalizations/reading/formal-minima.pdf) · [Earlier minimum Lean package](https://github.com/laurits-rognerud/clamped-rectangles/blob/72e802967642734a13ee4e44de5c20c35b0db78f/generalizations/packages/formal-minima.zip). The original rectangle release and dated intermediate materials are unchanged. The public package includes the complete final Lean sources, pins and reproduction checks. AI-generated proof; no human refereeing or worldwide priority claim.

[Version 2 · 22 December](https://github.com/laurits-rognerud/clamped-rectangles/releases/tag/v2.0.0) gives a proposed quantitative proof that the square uniquely minimizes the first clamped-plate eigenvalue among fixed-area rectangles. The script bounds the constants and checks the algebra. The functional-analytic steps in equations (3) and (4) still need independent review.

| Topic | Paper and supporting files |
| :--- | :--- |
| [The first clamped-plate eigenvalue of a rectangle](https://github.com/laurits-rognerud/clamped-rectangles) | [PDF · v2](https://github.com/laurits-rognerud/clamped-rectangles/blob/main/Clamped-Rectangles-v2.pdf) · [TeX](https://github.com/laurits-rognerud/clamped-rectangles/blob/main/Clamped-Rectangles-v2.tex) · [Checks](https://github.com/laurits-rognerud/clamped-rectangles/blob/main/verify.py) |

## Graph theory and discrete geometry

The regular-subgraph construction concerns **exactly** the prescribed order. Its checker tests the two finite templates. The orchard programs test configurations on 22 and 23 points. For distinct unions, the search covers triples on 9, 10 and 11 points.

| Topic | Paper and supporting files |
| :--- | :--- |
| [Regular induced subgraphs of prescribed order](https://github.com/laurits-rognerud/regular-induced-subgraphs) | [PDF](https://github.com/laurits-rognerud/regular-induced-subgraphs/blob/main/regular_subgraphs.pdf) · [TeX](https://github.com/laurits-rognerud/regular-induced-subgraphs/blob/main/regular_subgraphs.tex) · [Templates](https://github.com/laurits-rognerud/regular-induced-subgraphs/blob/main/check_templates.py) |
| [Five-point orchard problem](https://github.com/laurits-rognerud/five-point-orchard) | [PDF](https://github.com/laurits-rognerud/five-point-orchard/blob/main/Five_Point_Orchard.pdf) · [TeX](https://github.com/laurits-rognerud/five-point-orchard/blob/main/Five_Point_Orchard.tex) · [22 points](https://github.com/laurits-rognerud/five-point-orchard/blob/main/verify_orchard22.py) · [23 points](https://github.com/laurits-rognerud/five-point-orchard/blob/main/verify_orchard23.py) |
| [Distinct unions · Erdős #643](https://github.com/laurits-rognerud/erdos-643-distinct-unions) | [PDF](https://github.com/laurits-rognerud/erdos-643-distinct-unions/blob/main/Distinct_Unions.pdf) · [TeX](https://github.com/laurits-rognerud/erdos-643-distinct-unions/blob/main/Distinct_Unions.tex) · [Search](https://github.com/laurits-rognerud/erdos-643-distinct-unions/blob/main/finite_verify.cpp) · [Method](https://github.com/laurits-rognerud/erdos-643-distinct-unions/blob/main/finite_verification.md) |

## Arithmetic progressions

| Topic | Paper and supporting files |
| :--- | :--- |
| [Exact hitting numbers near the square-root scale](https://github.com/laurits-rognerud/progression-hitting-sets) | [PDF](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/near_square.pdf) · [TeX](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/near_square.tex) |
| [Counting minimum hitting sets](https://github.com/laurits-rognerud/progression-hitting-sets) | [PDF](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/counting.pdf) · [TeX](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/counting.tex) · [Counts](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/count_transversals.py) |
| [Finite sets and mixed van der Waerden numbers](https://github.com/laurits-rognerud/progression-hitting-sets) | [PDF](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/finite.pdf) · [TeX](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/finite.tex) · [Solver](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/check_mixed.cpp) · [Tests](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/verify_small.py) |
| [Mixed van der Waerden numbers below the diagonal](https://github.com/laurits-rognerud/progression-hitting-sets) | [PDF](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/subdiagonal/Subdiagonal_Thresholds.pdf) · [TeX](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/subdiagonal/Subdiagonal_Thresholds.tex) · [Checks](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/subdiagonal/verify_small.py) |
| [Finite witnesses · Erdős #142](https://github.com/laurits-rognerud/progression-hitting-sets) | [Notes](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/notes.md) · [Data](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/witnesses.json) · [Checker](https://github.com/laurits-rognerud/progression-hitting-sets/blob/main/verify_witnesses.py) |

## Unitary perfect numbers

The paper gives bounds on a possible sixth unitary perfect number. The two searches address different constraints on the whole number and on its components. The paper leaves finiteness open.

| Topic | Paper and supporting files |
| :--- | :--- |
| [Unitary perfect numbers · Erdős #1052](https://github.com/laurits-rognerud/erdos-1052-unitary-perfect) | [PDF](https://github.com/laurits-rognerud/erdos-1052-unitary-perfect/blob/main/Erdos_1052_Unitary_Perfect_Numbers.pdf) · [TeX](https://github.com/laurits-rognerud/erdos-1052-unitary-perfect/blob/main/Erdos_1052_Unitary_Perfect_Numbers.tex) · [Instructions](https://github.com/laurits-rognerud/erdos-1052-unitary-perfect/blob/main/REPRODUCTION.md) · [Total size](https://github.com/laurits-rognerud/erdos-1052-unitary-perfect/blob/main/check_total_size.py) · [Odd bases](https://github.com/laurits-rognerud/erdos-1052-unitary-perfect/blob/main/check_eleven.py) |

## OEIS notes

For A101785, the expression in the Hanna note follows from Kotěšovec’s earlier results. See the [attribution and references](https://github.com/laurits-rognerud/oeis-conjecture-notes#hannas-sequences-a101785-and-a101786). For the ζ(4) note the numerical error checks run through index 15. The all-index argument needs separate review.

| Topic | Paper and supporting files |
| :--- | :--- |
| [Bala’s rational corrections to ζ(4) · A013662](https://github.com/laurits-rognerud/bala-zeta4-corrections) | [PDF](https://github.com/laurits-rognerud/bala-zeta4-corrections/blob/main/bala_zeta4.pdf) · [TeX](https://github.com/laurits-rognerud/bala-zeta4-corrections/blob/main/bala_zeta4.tex) · [Checks](https://github.com/laurits-rognerud/bala-zeta4-corrections/blob/main/check_zeta4.py) |
| [Hanna’s constants · A101785 and A101786](https://github.com/laurits-rognerud/oeis-conjecture-notes) | [PDF](https://github.com/laurits-rognerud/oeis-conjecture-notes/blob/main/hanna-asymptotic-constants/hanna_constants.pdf) · [TeX](https://github.com/laurits-rognerud/oeis-conjecture-notes/blob/main/hanna-asymptotic-constants/hanna_constants.tex) · [Checks](https://github.com/laurits-rognerud/oeis-conjecture-notes/blob/main/hanna-asymptotic-constants/check_hanna.py) |
| [Inventory triangle row sums · A402613](https://github.com/laurits-rognerud/oeis-conjecture-notes) | [PDF](https://github.com/laurits-rognerud/oeis-conjecture-notes/blob/main/inventory-row-sums/inventory_rows.pdf) · [TeX](https://github.com/laurits-rognerud/oeis-conjecture-notes/blob/main/inventory-row-sums/inventory_rows.tex) · [Checks](https://github.com/laurits-rognerud/oeis-conjecture-notes/blob/main/inventory-row-sums/check_inventory.py) |

## Lean contributions

Bala’s A364118 in Open Math Agents · [Reduction · 1 Dec 2026](https://github.com/lefttosolve2/open-math-agents/pull/110409) · [Two lemmas · 4 Dec 2026](https://github.com/lefttosolve2/open-math-agents/pull/175989). These links identify the contributions to the larger formalization.
