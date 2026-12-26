# The inward comparison for an ordinary square

We give the bounded-domain version of [the two-visit estimate](targets.md). Write $B_\square=[-1,1]^2$, use $o$ as origin, and fix $r$ large and $N=r^{1+\delta}$. In a regular discrete disk of radius $N$ use the four axial marks and joint wiring. Let $J_r$ be the alternating arms from the four prescribed sides to the square $rB_\square$ about $o$. The bounded rounding conventions of [ratio §1](ratio.md) are allowed at the inner square. Write $b=(1,i,-1,-i)$ in the unit disk, with the same free intervals in cyclic order. There are absolute constants $\delta_0,c_0>0$ such that, for every fixed $0<\delta\le\delta_0$,
$$
          \Pr(J_r)=p_b((r/N)B_\square)+O(N^{-c_0}),              \tag{I1}
$$
where $p_b(H)$ is the continuum two-curve visit probability. The bound holds for all sufficiently large $r$ depending on $\delta$. It also holds with the actual four normalized marked images in place of $b$.

## 1. Coordinates

For specificity take the union of closed unit cells whose primal centers are within distance $N$ of $o$, the midpoint of the central edge. Take the interior and its dual polygon. This is a Jordan polygon. The sites and their complement are each connected by side steps, by moving towards or away from the center along coordinate directions. A diagonal checkerboard at a corner is impossible since the two sums of squared distances on opposite pairs agree. Mark a boundary vertex at each axial exit, using either end of the edge in case of a tie. These points lie within bounded distance of the respective Euclidean endpoints, with access along the axis followed by at most one boundary edge. Use $F_N$ for the map to the disk, with $F_N(0)=0$ and positive derivative.

In units of $N$ the domain lies between concentric disks of radii $1\pm C/N$. Hence
$$
          F_N(Nz)=z\exp H(z),\qquad |\operatorname{Re} H|\le C/N,
          \qquad H(0)\text{ real},
$$
by the maximum principle for the logarithmic modulus. On $|z|\le 1-N^{-1/2}$ this gives $H(z)=O(N^{-1/2})$ by the disk real-part estimate, and on $|z|\le1/2$ it gives $|H|+|H'|\le C/N$. For each axial mark the remaining segment from radius $1-N^{-1/2}$ has image diameter $O(N^{-c})$ by [primitive §4](primitive.md) since the segment and terminal edge are connected in the closed domain. Thus the four marked images differ from $b$ by $O(N^{-c})$. We can choose the exponent of $h=N^{-b_0}$ in [radial §1](radial.md) smaller than this $c$, so the initial angle margin required for comparison with the regular tuple holds. Comparing with the actual tuple needs only separation.

## 2. Comparing the visits

Set $\rho=r/N$, $w=N^{-\beta}$, with the small exponents chosen in the order of [targets §1](targets.md). In the initial disk coordinates of **both** lattice samples use exactly
$$
                          T(u)=\frac{\rho}{1+u} B_\square,
                  \qquad |u|\le 100w.
$$
The second sample is again an arbitrarily fine approximation to the marked unit disk. These sets satisfy (V7) by the same radial segment argument. Indeed, after division by $\rho$, the radial function $[(1+u)\max(|\cos\theta|,|\sin\theta|)]^{-1}$ is uniformly Lipschitz and bounded away from zero. The elapsed time bound is now $\log(C/\rho)\le C'+\delta\log N$. While the core is intact the physical conformal radius in the first experiment is at least $cr\ge N^{1/2}$ for large $N$ by the coordinate comparison and monotonicity. A mesh step at a target contour changes the parameter by $O(1/r)=o(w)$ there. The second sample meets all these scale and mesh requirements by choosing its mesh sufficiently small for fixed $N$.

Use [radial §§1–3](radial.md) and [targets §§2–3](targets.md) with the same four successive levels, now using [crowd §§1–2](crowd.md) in both samples. To check the only physical passages needed, a stopping cell still witnesses a visit since its open bond is on the growing strand. An untouched target connected to the center cannot be swallowed by a cell missing it. To switch the crossing in the packet, the ends of the bank paths can be continued in either color to a central region by following preimages of segments to zero. A fixed parameter slack of order $w$ leaves clearance at least $cwr$ in the first sample by §1, and arbitrarily many lattice steps in the second. Polygonal grid paths approximating these segments in either lattice stay inside the packet. All deterministic estimates of (V9) use only the disk coordinates. At a gap stop both systems have their ordinary remaining law, with the target at the margin in (V7). Thus the comparison (V10) holds with absolute power error uniform in sufficiently small $\delta$. The two open and closed inequalities at the end of targets §4 apply to the reference limit at fixed $N$. It remains to discard an $O(w)$ parameter margin in the **first** sample.

## 3. A nearest approach from the outside

For any fixed $K>0$, the probability in the first sample that both marked curves hit the closed square $(1+Kw)rB_\square$ but do not both hit $(1-Kw)rB_\square$ is $O_K(w^c)$ for some fixed $c>0$. Choose a marked curve witnessing the difference and a point on it minimizing the maximum norm. Its two endpoints lie far outside both squares. Put $q=w^{1/4}$.

If the point is within $10qr$ of a corner of $rB_\square$, that corner has a one-arm event from $12qr$ to $r/8$ in at least one color. Follow the bank on a passage from the point towards an endpoint and trim by a bounded mesh amount. This costs $O(q^c)$ by ordinary RSW on separated annuli with a buffer, summed over the four corners. All these local tests are deep inside the original disk since $N/r\to\infty$.

Otherwise take a side whose outward coordinate realizes the minimum maximum norm at this point. Use a grid of centers with spacing between $wr/2$ and $wr$ along that side of the **smaller** square, shifted several mesh units toward the center of the square. For one of these $O(1/w)$ centers the point is within $C_Kwr$, and inside radius $qr$ of this center the entire curve stays in the corresponding outer half-plane. Indeed both ends of that side are farther than $4qr$, and entering the opposite half-plane there would enter the smaller square. The two opposite passages of the curve give three half-plane bank arms between scales $C'_Kwr$ and $qr/2$ as in [targets §4](targets.md). With this slack the bank paths are on the required side of the line even after lattice rounding. By [DMT Proposition 6.6, (6.7)](https://arxiv.org/pdf/2007.14707#page=26), duality and buffered mixing, the total cost is at most
$$
                 C_K w^{-1}(w/q)^2=C_K w^{1/2}.
$$
This proves the assertion.

Finally the targets in the first sample at $|u|\le 50w$ pull back to sets between the physical squares of radii $(1\pm 60w)r$ for all large $N$, by §1. The error in replacing a visit test by $J_r$ is covered by the same estimate with a larger fixed $K$. In detail, visits by both curves a full margin inside the prescribed square permit switching the crossing inside a slightly smaller square by the bank construction of §2. The two opposite fillings then give simple crossing paths of each color. Truncate each from both ends at the prescribed square. These four arms are disjoint, since their outer portions use unchanged edges and each full path has to enter the packet. Conversely four arms to the prescribed cutoff allow the two fillings inside the slightly larger square. A pairing outside a further enlarged square would already fix one of the two colors there, so both curves must visit it. Fixed translations of the inner center and terminal mesh layers fit inside the margins. These observations and (V10) with the two reference limit inequalities give (I1), decreasing $c_0$ if needed.
