# Annular crossings from a volume estimate

Assume the one-arm comparison (A) from the [README](README.md) with $0<a<1$. We show that
$$
 \chi(r)\ge c r^3\pi(r)^2\quad\text{for all }r\ge1
 \tag{B}
$$
is equivalent to Aizenman's Type I condition. We also obtain a bound at all pairs of scales. We use two inputs from [Feng's one-arm preprint](https://arxiv.org/pdf/2612.24674), specifying below the range in which its argument is used.

## 1. Relative decay

First, (A) implies that for some $b>0$,
$$
 \pi(R)/\pi(r)\le C (R/r)^{-b},\qquad R\ge r\ge1.
 \tag{7}
$$
The absolute polynomial estimate at $r=1$ alone would not ensure this. We detail how to use [Feng, Lemmas 5–9 and the proof of Proposition 3](https://arxiv.org/pdf/2612.24674#page=10) when the exponent $a$ in our hypothesis can exceed $1/2$.

It is enough to find an integer $M>1$ and $q<1$ with $\pi(Mr)\le q\pi(r)$ for all sufficiently large $r$, by iteration. Otherwise there are arbitrarily large scales $n_j$ with $\pi(j^2 n_j)>(1-1/j)\pi(n_j)$. Along $r=j n_j$ we have $\pi(\lfloor t r\rfloor)/\pi(r)\to1$ for every fixed $t>0$. Also $r\pi(r)\to\infty$ by (A).

On that sequence consider $l+1$ points with $l=\lfloor r/(100d)\rfloor$, $d=3$, and $|x_i-x_j|\ge|i-j|$ as in Feng's Lemma 5. Let $Y$ count those with an open arm to distance $h$ from themselves, $2r\le h\le8r$. We claim uniformly
$$
 \mathbb EY\sim(l+1)\pi(r),\qquad
 \operatorname{Var}Y=o((r\pi(r))^2).
$$
The mean follows from monotonicity on the indicated range. The diagonal terms are negligible by $r\pi(r)\to\infty$. For $|i-j|\ge\epsilon r$ use disjoint balls of radius $\lfloor\epsilon r/3\rfloor$ at the starts, with fixed small $\epsilon>0$. The covariance is at most $\pi(\lfloor\epsilon r/3\rfloor)^2-\pi(h)^2=o(\pi(r)^2)$. For the closer pairs use [(2)](paths.md), keeping one arm long. Their total contribution is at most
$$
 C r\pi(r)\sum_{j=1}^{\lfloor\epsilon r\rfloor}\pi(\lceil j/2\rceil)
 \le C\epsilon^{1-a}(r\pi(r))^2 .
$$
Let $\epsilon$ decrease to zero. This proves the claimed estimates.

These are precisely the conclusions of Feng's Lemma 5. In that proof the restriction to exponent below $1/2$ controls the close pairs by a sum of squares. Our estimate replaces this part. The rest of the contradiction applies with no change. To make clear its dependencies, Lemma 6 uses only this uniform mean and variance conclusion, symmetry and positive association to connect the points to prescribed portions of faces with probability tending to one. Lemmas 7 and 8 transfer it to block connections by the finite-graph path comparison of Theorem 2 and a deterministic chain of boxes. Lemma 9 uses Lemma 6 for the initial block. The six exploration steps on [pp. 14–15](https://arxiv.org/pdf/2612.24674#page=14) use the conclusions of Lemmas 8 and 9 at one sufficiently large scale to get percolation strictly below criticality. They have no further dependence on the exponent in the close-pair estimate. This contradiction proves (7).

## 2. A random target for deterministic paths

Assume (B). For $r\ge1$ abbreviate $\pi_r=\pi(r)$. We have
$$
 \chi(r)\le C r^3\pi_r^2 .
 \tag{8}
$$
Indeed at distance $s\ge3$ a two-point connection requires arms in two disjoint balls of radius $\lfloor s/3\rfloor$. Sum over distances using (A), so that the sum of $s^2\pi(s)^2$ to $r$ costs at most $Cr^3\pi_r^2$. The bounded distances are absorbed by the same bound.

Choose a sufficiently large fixed integer $L$ and the annulus $D=B_{Lr}\setminus B_{4r}$. For any $y\in B_{2r}$,
$$
 \sum_{z\in D}\Pr(y\leftrightarrow z)
 \ \ge\ \chi((L-2)r)-\chi(6r)
 \ \ge\ c_L r^3\pi_r^2 .
 \tag{9}
$$
Indeed (A) and (B) give growth at least by a factor $c(L-2)^{3-2a}$ relative to $r^3\pi_r^2$ for the first term. Use (8) on the second.

Independently mark each site of $D$ with probability
$$
 \rho=\frac{c_0}{r^3\pi_r},
$$
choosing $c_0>0$ small enough for all $r$ by (A). For $y\in B_{2r}$ let $V_y$ count the marked sites connected to $y$. Then
$$
 \mathbb E V_y\asymp\pi_r,\qquad
 \mathbb E V_y^2\le C\pi_r.
 \tag{10}
$$
Use (8)–(9) for the first estimate and for the diagonal in the second. For distinct $z,z'\in D$ put $s=|z-z'|$. Connections of $y$ to both require an arm of length $r$ at $y$ and arms at $z,z'$ of length $\min\{\lfloor r/3\rfloor,\lfloor s/3\rfloor\}$, in three disjoint balls. Thus their combined contribution to the second moment is bounded by
$$
 C\rho^2 r^3\pi_r \sum_{s=1}^{2Lr}
 s^2\pi(\min\{\lfloor r/3\rfloor,\lfloor s/3\rfloor\})^2
 \le C_L\rho^2 r^6\pi_r^3\le C_L\pi_r ,
$$
using (A). Consequently $\Pr(V_y>0)\ge c\pi_r$.

Now fix **any** deterministic path crossing from $\partial B_{2r}$ to $\partial B_r$ in that annulus. Select $r+1$ sites $y_i$ on it at successive radial levels. Let $N$ count the selected sites with $V_{y_i}>0$. By (10) and the second moment bound, $\mathbb E N\ge c r\pi_r$. Also $\mathbb E N^2\le C(r\pi_r)^2$ by the same calculation as [(3)](paths.md). Indeed every successful vertex has an arm of length at least $2r$, and (2) with $h=2r$ plus (A) suffices including the bounded values of $r$. Thus there is a uniform positive probability that the path connects to a mark. This proof uses only the **averaged** lower bound (B) on two-point connections.

## 3. Transfer to a crossing

Write $H(r,R)=\Pr(B_r\leftrightarrow\partial B_R)$. For $R\ge2Lr$ add two vertices to the graph, $o$ joined deterministically to all points of $\partial B_R$ and $t$ joined independently to each point of $D$ with probability $\rho$. These last edges represent the marks.

We use [Feng, Theorem 2, inequality (2)](https://arxiv.org/pdf/2612.24674#page=2). In an independent finite edge model the probability of failing to connect $o$ to $t$, conditional on $o$ connecting to $B_r$, is at most the cube root of the maximum unconditional probability that a fixed simple path from $o$ to $B_r$ fails to connect to $t$. Paths are stopped on reaching $B_r$ and need not be open.

Every such path either already contains $t$ or includes a path segment of the kind in §2. Thus this maximum is bounded away from one. Formally take a finite box containing $B_R$ and the extra vertices. For each fixed $r,R$ the box can be taken so large that the connection lower bound in §2 holds with half its constant inside the box. This follows by increasing finite boxes for the finitely many possible simple annular path segments. Adding the two vertices preserves these lower bounds. The presence of $t$ might also create new paths to $B_r$, which only increases the probability of the conditioning event.

It follows that in this finite graph
$$
 c H(r,R)\le \Pr(o\leftrightarrow t)
 \le \rho\sum_{z\in D}\Pr(z\leftrightarrow\partial B_R)
 \le C\,\frac{\pi(\lfloor R/2\rfloor)}{\pi_r}.
$$
For the first inequality an original crossing already has a witness in $B_R$. In the second inequality the probabilities inside the sum are the original unrestricted ones. Indeed use the last edge of a simple path to $t$, with the preceding lattice portion starting on $\partial B_R$ and not using either added vertex.

Conversely an arm from zero to $R$ requires an arm to $r$ using edges inside $B_r$ and a connection from $\partial B_r$ to $\partial B_R$ using only edges outside the induced edge set of $B_r$. Use its last exit. By independence and (A), including bounded ratios $R/r$, we obtain
$$
 \frac{\pi(R)}{\pi(r)}\le H(r,R)\le C\frac{\pi(R)}{\pi(r)}
 \qquad(1\le r<R).
 \tag{11}
$$
Together with (7) this proves Type I.

## 4. Necessity of (B)

For this implication no relative arm assumption is needed. Under Type I the number of disjoint-cluster crossings of the annulus $B_{2r}\setminus B_{r-1}$ has bounded expectation. Here clusters are taken in the induced graph of the annulus. Indeed cover $\partial B_r$ by boundedly many translates of $B_{\lfloor s r\rfloor}$ centered on it, for a fixed Type I ratio $s$. Each crossing touching one of these small boxes must connect it to distance $r$ about its center. Distinct crossing clusters give disjoint witnesses, so their count for that box has a geometric upper tail by the disjoint occurrence inequality and Type I. Adjust constants at bounded $r$.

Let $X$ count sites in $B_r$ with an arm of length $4r$. The number of their distinct full clusters is at most the number $N$ of crossing clusters just bounded. If $n_i$ are the sizes of the intersections of all full clusters with $B_r$, Cauchy–Schwarz gives
$$
 (|B_r|\pi(4r))^2=(\mathbb EX)^2\le
 \mathbb E N\,\mathbb E\sum_i n_i^2
 \le C |B_r|\chi(2r).
$$
This already gives the needed estimate with slightly changed scales. More precisely, for a prescribed $m\ge8$ apply it at $r=\lfloor m/4\rfloor$. Then $\chi(m)\ge\chi(2r)$ and $\pi(4r)\ge\pi(m)$. This proves (B).
