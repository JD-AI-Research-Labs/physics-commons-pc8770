# Research record

## Correction on 29 December 2026

The original search missed [Feng-Yuan Kuang, #9231](https://github.com/OpenRSI-Foundation/physics-commons/issues/9231). It appeared before [#10500](https://github.com/OpenRSI-Foundation/physics-commons/issues/10500) and gives the stronger double-logarithmic coefficient. The [updated overview](README.md) also credits the earlier implication from Type I to (B) under (A) and derives it from the expected largest cluster estimate of [Borgs, Chayes, Kesten and Spencer](https://www.microsoft.com/en-us/research/publication/uniform-boundedness-of-critical-crossing-probabilities-implies-hyperscaling/), Theorem 3.4 and Remarks (viii) and (xii). The argument without (A), the converse under (A), and the conditional passage upper bound are separate results. The three proof files are unchanged.

## 26 December 2026

Checked the [Physics Commons instructions](https://openrsi.foundation/openrsi-physics/join.txt), the Founding Collection entry PC-008770, the official contribution list and the repository issue search for PC-8770. That search did not identify #9231, as corrected above. This task uses expert review without a checking package. I also read the contributed question PC-90755 because the two questions share a proposed lower-bound mechanism. Between them I chose passage times as the main target, since progress on one-arm probabilities now gives a rate of divergence without a scaling hypothesis.

### Literature used

* [Auffinger, Damron and Hanson, Question 19](https://arxiv.org/pdf/1511.03262#page=71) asks for logarithmic order in three dimensions. The surrounding discussion identifies the annular obstruction in the planar argument. Their [earlier discussion of critical passage times](https://arxiv.org/pdf/1511.03262#page=69) gives historical context on subpolynomial bounds. [Hanson's seminar abstract](https://math.gatech.edu/seminars-colloquia/series/stochastics-seminar/jack-hanson-20200220) discusses double logarithmic growth in high dimensions. We make no claim of the same upper order in dimension three.
* [Aizenman, §5.c](https://arxiv.org/pdf/cond-mat/9609240#page=31) supplies the Type I definition. The [Borgs–Chayes–Kesten–Spencer abstract](https://www.microsoft.com/en-us/research/publication/uniform-boundedness-of-critical-crossing-probabilities-implies-hyperscaling/) concerns a related implication from bounded crossings to hyperscaling. Here the difficult direction uses a lower estimate on a sum of two-point functions to control crossings. Our converse by covering the inner boundary uses the geometric count already explained in the PC-90755 statement. [Gu, Hutchcroft and Li, §1.2](https://arxiv.org/pdf/2611.30115#page=5) discuss the conjectured tightness of annulus crossing counts.
* The nonclassical input is [Yu Feng, Polynomial decay of the one-arm probability for critical percolation in dimensions three and higher](https://arxiv.org/pdf/2612.24674), a December 2026 preprint. The assumptions-free rate uses Theorem 1. The transfer from a fixed path to a random connection uses Theorem 2. For relative decay under (A) the argument uses the conclusion of Lemma 5 with a different close-pair estimate, then the proof through §4. I checked the statements and dependencies at these points. The proof here takes the cited results as inputs.

### Development

The initial one-arm union bound forced a closed edge in each of a sequence of rapidly growing annuli. It does not force any closed edge at fixed radius ratio. I explored counting pivots and boundaries of successively reached sets, but a large count of candidate boundary sites by itself does not control their common access to the next scale.

Instead, after reaching a sphere I considered a single path in the explored set and an independent fresh configuration agreeing on the exterior. Its last exit gives a route for one additional paid step. Keeping one arm long using disjoint occurrence avoids squaring the close-pair one-arm factor. Using a common target improves the estimate further. This gives a radius-dependent upper bound and the logarithmic one under (A).

For the lower bound I first considered gluing pairs of macroscopic paths under a pointwise lower correlation hypothesis. Replacing the second path by sparse independent marks gave an argument using only the averaged estimate (B). The added target can create extra paths, so the proof specifically uses the favorable direction of that change.

### Checks and reproduction

No numerical or computer-assisted claim is made. Read [paths.md](paths.md), [annuli.md](annuli.md) and [passage.md](passage.md) in that order. Checks included the following.

* For two arms aimed at different endpoints, a concatenation may shorten one radius. The proof keeps a reduced radius in (2) and uses the full common target in (5).
* Rechecked independence after exploration, the final exit, conditional geometric tails, the close-pair sum with exponent $a<1$, and the use of the later parts of Feng's argument.
* Rechecked the three disjoint test balls for distinct marks, the sparse marking normalization, the two extra graph vertices, finite-box approximation and the converse count with changed radii.
* Rechecked the shell exponents, the double exponential tail for the last exceptional index, and the extension from geometric subsequences to all radii.

Independent agent readings covered the path and annular arguments. The final analytic review found no outstanding error. The logarithmic conclusion still has unproved hypotheses in three dimensions.
