# Lower bounds by separate annuli

Use the [notation in the README](README.md). Between levels $r<R$ use only edges with both endpoints in $B_R$ except those with both endpoints in $B_r$. Any path from zero to distance at least $R$ crosses these edges from $\partial B_r$ to $\partial B_R$, by taking the last exit before the first visit to $\partial B_R$. The existence of such an open crossing is equivalent to $B_r\leftrightarrow\partial B_R$. Therefore a failed crossing forces one closed edge of the path in this edge set. For adjacent annuli the edge sets are disjoint.

## 1. Without scaling assumptions

Fix $0<\alpha<\alpha_*$ and $b>2/\alpha$, and use $r_j=\lceil\exp(b^j)\rceil$ for $j\ge0$. By a union bound from the inner boundary and $\pi(m)\le C_\alpha m^{-\alpha}$,
$$
 \Pr(B_{r_j}\leftrightarrow\partial B_{r_{j+1}})
 \le C r_j^2\pi(r_{j+1}-r_j)
 \le C_\alpha' \exp[-(\alpha b-2)b^j].
$$
Write $K$ for one plus the last index with an open crossing, taking $K=0$ if there is none. Then
$$
 \Pr(K>k)\le C e^{-c b^k}\qquad(k=0,1,\ldots).
$$
Beyond this random index every annulus costs at least one, so simultaneously for all $n\ge3$,
$$
 T_n\ge \frac{\log\log n}{\log b}-C-K .
$$
For each $c_0<1/\log(2/\alpha_*)$ we can choose $\alpha,b$ so that $c_0<1/\log b$. This gives
$$
 \Pr(T_n\le c_0\log\log n)\le
 C\exp[-c(\log n)^{\,1-c_0\log b}]
 \qquad(n\ge3).
$$
The claimed liminf results follow by taking a countable sequence $b\downarrow 2/\alpha_*$ and using integrability of each corresponding $K$ for the mean. The only input here beyond the union bound is the positive one-arm decay exponent from the [December 2026 preprint of Feng](https://arxiv.org/pdf/2612.24674#page=2).

## 2. Under Type I

Take a fixed integer $M>1/s$ with $s$ from the definition of Type I. In the annuli from $M^j$ to $M^{j+1}$, the probability of failure of an open crossing is bounded below by a fixed $\delta>0$ for all sufficiently large $j$. These failures are independent by the edge convention above. Thus among the first $k$ annuli, at least $\delta k/2$ fail except with probability $C e^{-c k}$, by the exponential moment bound for independent indicators. It follows that
$$
 \Pr(T_n<c'\log n)\le C n^{-c}
$$
for a suitable $c'>0$ and all $n\ge2$. This gives the mean lower bound. Applying Borel–Cantelli at $n=M^k$ and using monotonicity gives the almost sure eventual lower bound with a possibly smaller constant. The same subsequence argument applied to [(6)](paths.md) with $u=\log n$ gives the almost sure eventual upper bound under (A).
