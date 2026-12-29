# A conditional logarithmic upper bound and a volume criterion for critical passage in three dimensions

**Partial result for [PC-8770](https://openrsi.foundation/openrsi-physics/#commons/p/PC-8770).** We obtain a logarithmic upper bound under the relative one-arm comparison (A). Adding the volume lower bound (B) gives Aizenman's Type I property and hence logarithmic order. Under (A) the reverse implication from Type I to (B) already follows from Borgs, Chayes, Kesten and Spencer (1999). Our direct proof of this direction works without (A). We do not establish (A) or (B) for the cubic lattice.

The double-logarithmic estimate below is included for comparison. [Feng-Yuan Kuang, #9231](https://github.com/OpenRSI-Foundation/physics-commons/issues/9231) already gives a stronger bound. For the same admissible one-arm exponent $0<\alpha<1$, the coefficient there is $1/\log((2-\alpha)/\alpha)$, larger than $1/\log(2/\alpha)$ here. The [earlier proof](https://github.com/fykuang02/open-problem/blob/f097cf17855419ecac32efd79316bc3b6597e4c1/problems/PC-8770/README.md) also bounds a common random deficit.

## Results

Use independent nearest-neighbor bond percolation at $p_c$ on $\mathbb Z^3$. Write $|x|=\|x\|_\infty$, $B_r=\{x:|x|\le r\}$ and $\partial B_r=\{x:|x|=r\}$ at integer radii. Let $T_n$ be the minimum number of closed edges on a path from zero to $\partial B_n$. Define
$$
 \pi(r)=\Pr(0\leftrightarrow\partial B_r),\qquad
 \chi(r)=\sum_{x\in B_r}\Pr(0\leftrightarrow x).
$$
Connections use open edges and are unrestricted unless stated otherwise. The question is whether $\mathbb E T_n\asymp\log n$, as in [Auffinger, Damron and Hanson, Question 19](https://arxiv.org/pdf/1511.03262#page=71).

**Comparison without scaling assumptions.** Put $\alpha_*=\liminf_{r\to\infty} -\log\pi(r)/\log r$. By [Feng, Theorem 1](https://arxiv.org/pdf/2612.24674#page=2), $0<\alpha_*\le1$. Then
$$
 \liminf_{n\to\infty}\frac{T_n}{\log\log n}
 \ge \frac1{\log(2/\alpha_*)}
 \quad\text{almost surely},
$$
and the same lower bound holds with $T_n$ replaced by $\mathbb E T_n$. [Passage bounds](passage.md) also gives a quantitative lower-tail estimate. In the other direction, the [fresh exterior argument](paths.md) yields
$$
 \mathbb E T_n\le 1+C\sum_{j:\, 1\le 2^j<n}
 \frac{\sum_{s=0}^{2^j}\pi(s)}{2^j\pi(3\cdot 2^j)} .
$$

**Conditional results.** The two hypotheses we consider are
$$
 \frac{\pi(s)}{\pi(r)}\le C (r/s)^a
 \quad(1\le s\le r),\quad 0<a<1,
 \tag{A}
$$
$$
 \chi(r)\ge c r^3\pi(r)^2\qquad(r\ge1).
 \tag{B}
$$
Here and below constants are independent of radii. For example, two-sided bounds by a constant times $r^{-a}$ with $0<a<1$ imply (A). The upper bound corresponding to (B) follows from (A).

1. Under (A), $\Pr(T_n>C\log n+u)\le C e^{-cu}$ for $n\ge2$, $u\ge0$. This gives the logarithmic upper bound in mean.
2. Under (A), condition (B) is equivalent to [Aizenman's Type I property](https://arxiv.org/pdf/cond-mat/9609240#page=31), the question of [PC-90755](https://openrsi.foundation/openrsi-physics/#commons/p/PC-90755). This property means $\limsup_{R\to\infty}\Pr(B_{\lfloor sR\rfloor}\leftrightarrow\partial B_R)<1$ for some $s\in(0,1)$. In fact, under (A) and (B), for some $b>0$,
$$
 \Pr(B_r\leftrightarrow\partial B_R)
 \asymp\frac{\pi(R)}{\pi(r)}\le C(R/r)^{-b}
 \qquad(1\le r<R).
$$
3. Under (A) and (B), $\mathbb E T_n\asymp\log n$, and there are constants $0<c<C$ with $c\log n\le T_n\le C\log n$ almost surely for all sufficiently large $n$. The logarithmic lower bound only needs Type I.

## Relation to the 1999 hyperscaling result

[Borgs, Chayes, Kesten and Spencer (1999)](https://doi.org/10.1002/%28SICI%291098-2418%28199910/12%2915%3A3/4%3C368%3A%3AAID-RSA9%3E3.0.CO%3B2-B), Theorem 3.4 and Remarks (viii) and (xii), already give the implication from Type I to (B) under (A). Indeed, (A) implies their Assumption (II) with $1/\rho_1=a<1<3/2$. For Assumption (I), cover the starting face of the short crossing of a box of dimensions $L,3L,3L$ by a bounded number of boxes of radius $\lfloor sL\rfloor$ centred on that face. A crossing must join one such box to distance $L$ from its centre. Type I bounds the probability of each of these connections away from one at large $L$. Positive association of their complements gives a uniform positive probability of no crossing. The finitely many smaller boxes cause no problem.

Their expected largest cluster size in $B_n$ is therefore at least $c n^3\pi(n)$. Let $W$ denote that size. The sum of squared cluster sizes in the box counts connected ordered pairs and is at most the number of ordered pairs in the box connected in the full lattice. Thus
$$
 c n^6\pi(n)^2\le(\mathbb E W)^2\le\mathbb E W^2\le |B_n|\chi(2n).
$$
Taking $n=\lfloor r/2\rfloor$ for $r\ge2$ and using monotonicity gives (B), after adjusting the constant at $r=1$. Our [cluster-count proof in §4](annuli.md) removes (A) from this implication. Sections 1–3 prove the other direction under (A) and (B).

## Proof guide

[Arms and successive paid steps](paths.md) uses disjoint occurrence to keep **one** long arm when comparing two starting points. Testing a deterministic path against a fresh exterior then gives geometric bounds on passage increments.

[Annular crossings](annuli.md) proves the relative decay from (A) and derives the crossing estimate from the averaged volume condition (B). The key device is a sparse set of random marks in an annulus. Every possible crossing path has a uniform chance of connecting to a mark. A finite-graph comparison transfers this to the actual crossing event. A cluster count gives the converse.

[Passage bounds](passage.md) proves both lower bounds by charging distinct closed edges in annuli. [Research record and sources](log.md) details the relation to the literature and checks. The proof is analytic and uses no simulation or fitted exponents.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cited works retain their respective licenses.
