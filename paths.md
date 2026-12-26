# Arms from a path and the growth of a passage ball

Use the [notation of the theorem](README.md), in particular the maximum norm, and set $\pi(0)=1$. We use the [van den Berg–Kesten disjoint occurrence inequality](https://arxiv.org/pdf/1511.03262#page=68) for increasing events on independent bits. All applications can be made in finite boxes.

## 1. Two arms, with one kept long

Suppose $x,y$ are distinct vertices at distance $s$, and each has an open arm to distance $h$ from itself. Write $m=\lfloor h/5\rfloor$. If $s\le h/2$ then there are edge-disjoint witnesses to

$$
 \text{an arm to }m\text{ from one start and one to }
 \min\{m,\lceil s/2\rceil\}\text{ from the other}.
 \tag{1}
$$

Indeed choose simple witnessing paths. If disjoint they suffice. Otherwise consider the first point on the path from $x$ lying on the path from $y$. One of its distances from the starts is at least $s/2$. If this is the distance from $x$, use the incoming prefix from $x$ and the whole arm from $y$. If it is the distance from $y$, use the prefix from $y$ and concatenate the prefix from $x$ with the remaining suffix from $y$. The endpoint of that suffix is at least $h-s\ge h/2$ from $x$. If $s>h/2$, simply use disjoint balls of radius $m$ at the starts.

Accordingly the bound we use in all cases is
$$
 \Pr(x,y\text{ both have arms to }h)
 \le 2\pi(\lfloor h/5\rfloor)
             \pi\big(\min\{\lfloor h/5\rfloor,\lceil s/2\rceil\}\big).
 \tag{2}
$$
The prefix and suffix witnesses in the first case share no edges, which suffices for the inequality.

Consequently, for $r+1$ points $x_i$, $0\le i\le r$, with $|x_i-x_j|\ge |i-j|$ and $N=\sum_i1_{\{x_i\text{ has an arm to }10r\}}$,
$$
 \mathbb E N=(r+1)\pi(10r),\qquad
 \mathbb E N^2\le C r\pi(2r)\sum_{j=0}^r\pi(j).
 \tag{3}
$$
Every path spanning distance $r$ supplies such points, for example by taking the first visits to the successive distance levels. Under (A) the sum in (3) is at most $Cr\pi(r)$, including its initial one since $r\pi(r)\ge c r^{1-a}$. The second moment bound gives
$$
 \Pr(N>0)\ge c>0
 \tag{4}
$$
uniformly in $r$ and the points.

## 2. Successive paid steps

Let $A_j$ consist of all sites reachable from zero using at most $j$ closed edges. These sets are finite almost surely by the polynomial one-arm bound, since $A_0$ is finite and each next set adds only the open clusters of neighbors. Reveal $A_0$ by exploration from zero. Then iteratively reveal the open clusters off the current set starting from all its neighboring sites. The boundary edges of $A_j$ are closed. Conditional on the exploration, edges with both endpoints outside $A_j$ remain independent with parameter $p_c$. Indeed reaching a vertex only requires inspecting edges incident to vertices already reached. One can justify this first on each finite exploration history.

At any such stage with $B_r$'s boundary reached and $B_{2r}$'s boundary not yet reached, choose a path in $A_j$ from zero to $\partial B_r$. Generate a fresh configuration by keeping the independent exterior and using new independent bits on all other edges. If the chosen path has a connection to $\partial B_{2r}$ in this configuration, then $A_{j+1}$ reaches that boundary in the original configuration. Use the **last** exit from $A_j$ of a witnessing path, paying one for that edge. The remaining edges are open in the original exterior. This comparison does not require independence of different choices of the path.

By (4) the conditional chance of this step succeeding is at least a constant under (A). We can also give an estimate without (A), using a common target rather than centered arms. Choose the $r+1$ sites $x_i$ on the path at radii $i$ and use the fresh field. Write $W_i=\{x_i\leftrightarrow\partial B_{2r}\}$ and $M=\sum_i1_{W_i}$. For $i\ne j$ put $l=\lceil|i-j|/2\rceil$. The prefix argument of §1 gives
$$
 \Pr(W_i\cap W_j)\le(\Pr(W_i)+\Pr(W_j))\pi(l).
$$
Indeed, the concatenated path still reaches the common target, and either path alone extends at least distance $r$ from its start. Hence $\mathbb E M^2\le C \mathbb E M\sum_{j=0}^r\pi(j)$. Since $\Pr(W_i)\ge\pi(3r)$, the chance of success is at least
$$
 b_r=c\,\frac{r\,\pi(3r)}{\sum_{j=0}^r\pi(j)}
 \tag{5}
$$
with a sufficiently small universal constant. Write $T_r=\min\{j:A_j\cap\partial B_r\ne\varnothing\}$. Conditional on exploration through $T_r$, the increment $T_{2r}-T_r$ is stochastically bounded above by a geometric variable on $\{1,2,\ldots\}$ of success probability $b_r$. This follows by conditioning at each additional step, with zero increment allowed if the larger target was reached already. Since $T_1\le1$ it follows that
$$
 \mathbb E T_n\le 1+\sum_{j:\, 1\le 2^j<n} b_{2^j}^{-1}.
$$
Under (A) the conditional geometric variables have a common exponential moment bound at some fixed positive parameter. Iterating conditional expectations over the dyadic scales bounds $\mathbb E\exp(cT_n)$ by a fixed power of $2n$. Hence
$$
 \Pr(T_n>C\log n+u)\le C e^{-cu}\qquad(n\ge2,\ u\ge0).
 \tag{6}
$$
