# Two visits to a square with a power error

We use the exterior four-marked setup and [the radial comparison](radial.md). Let $K$ be the initial closed obstacle containing the origin, $U=\widehat{\mathbb C}\setminus K$ and $F:U\to\mathbb D$ the map with $F(z)=A/z+O(z^{-2})$ at infinity, $A>0$. Assume the prescribed dual polygon, joint wiring, and
$$
   \operatorname{diam}K\asymp A,\qquad
   c N^{1-2\delta}\le A\le C N^{1-\delta}.
$$
Use $D=N$ or $2N$. Write $T(u)=F(\{|z|_\infty\ge D(1+u)\})$, including zero in that image. If the four initial marked images have minimum separation at least $N^{-\nu_*}$, then
$$
 \left|P_{\rm ext}(\text{both marked curves visit }|z|_\infty\ge D)
        -P_{\rm disk}(\text{both visit }T(0))\right|\le C N^{-c_*}. \tag{V6}
$$
The second law is the continuum four-marked law with these images. All three exponents $\delta_0,\nu_*,c_*$ can be fixed positive, with (V6) valid for each $0<\delta\le\delta_0$ as $N$ tends to infinity. The starting size for the estimate can depend on $\delta$. Either microscopic convention for the visit from [ratio §1](ratio.md), including the filling test on a square packet of bonds, gives the same estimate.

## 1. Reference domain and scales

Compare with a lattice polygon in an arbitrarily fine regular approximation to the marked unit disk. In each sample use its own initial centered chart. The target sets to be compared in these coordinates are the **same** $T(u)$. In the reference sample take the mesh as small as needed for each fixed $N$, with initial angles within $h$ of the exterior ones and the center in the interior of a cell. In particular use the scale bounds of (V1) throughout the protected part below. The joint comparison of the two lattice samples will be uniform as this reference mesh tends to zero.

Take $h=N^{-b}$, $\ell=h^{1/100}$ and $d=N^{-\nu}$ as in (V1), with $\nu_*\le\nu/2$. Write $w=N^{-\beta}$. We first choose $b$ in $h=N^{-b}$, then take $\nu$ sufficiently small, $\beta$ sufficiently small relative to $\nu$, and finally $\delta_0$ sufficiently small relative to $\beta$. Constants in subsequent polynomial bounds are absolute apart from fixed comparability factors. We use $|u|\le 1/4$ and, more particularly, $|u|\le 100w$.

Put $r=A/D$. After dividing disk coordinates by $r$, all these targets are uniformly bi-Lipschitz images of the filled unit square. More explicitly, in the coordinate $y=D/z$ the shapes are bounded by the radial graphs
$$
      |y|=\frac{\max(|\cos\arg y|,|\sin\arg y|)}{1+u}.
$$
They contain a fixed disk and have uniformly Lipschitz radial functions with fixed upper and lower bounds. The map $y\mapsto F(D/y)/r$ has derivative $1+O(r)$ on $|y|\le 3$, by the normalized univalent expansion at zero on a disk of radius comparable to $1/r$ and distortion. Consequently the distance between contours separated by parameter $w/8$ is at least $c r w$. If a remaining disk-coordinate domain $V$ contains $T(u)$, under its map centered at zero all of $T(u+w/8)$ has image inside
$$
                       \{|z|\le1-\lambda\},\qquad \lambda=c_1 w^{C_1}.  \tag{V7}
$$
Indeed follow the image of the radial segment from zero to the point in $y$ coordinates. Its distance to the complement of the larger target is bounded below by a constant times $r$ times the remaining radial length to the larger contour in those coordinates, by the Lipschitz radial bounds. The hyperbolic length in $V$ is at most $C(1+\log(1/w))$ by Koebe's theorem. This gives (V7). We use the same estimate with any fixed fraction of this parameter margin, decreasing $\lambda$ once if necessary. Choose $\beta$ so $\lambda\ge N^{-\nu/2}$.

While a target is protected, elapsed radial time is bounded by
$$
                       T_0=\log(C/r)\le C'+2\delta\log N           \tag{V8}
$$
since the remaining domain contains a centered disk of radius $c r$. In particular the scale in the exterior only increases, and in the reference sample the physical conformal radius remains at least a constant times $r$ in unit disk units. The reference mesh can therefore ensure the required lower bound also there. We may check these assertions one step at a time in the protection argument. Contacts with a cell in a target collar change $u$ by $o(w)$ at most, since the mesh in the original square coordinates is one and in the reference experiment can be arbitrarily small. For the latter use distortion of the initial chart on a fixed central disk.

## 2. Tracking a protected point

Here is a deterministic implication of the angle estimates. At the end of any sequence of coupled blocks satisfying them, if one sample has retained the whole $T(u)$, the other still contains every point of $T(u+w/8)$, provided the time bounds (V8) hold. The containment concerns the component of zero. It applies also with the samples reversed. We give details, since absolute continuity of a curve limit alone would give no such rate.

Take any point in the smaller set. In the first sample its successive images $z$ stay in $|z|\le1-\lambda$ by (V7) and decreasing domains. Write $\theta$ for the active angle as a function of elapsed time. The cost controlling the linearized field in (V2) is at most
$$
             \sum_{\rm steps}\frac{\tau}{|e^{i\theta}-z|^2}
                   \le C(1+T_0+\log(1/\lambda)).                  \tag{V9}
$$
Here $z,\theta$ are taken at step starts. For $|z|<1/2$ use $4\tau$. On all steps, the increment of $-\log(1-|z|^2)$ is
$$
              \frac{2|z|^2\tau}{|e^{i\theta}-z|^2}
                        +O(C\lambda^{-C}h^3)
$$
by (V2). Sum this telescoping relation and use nonnegativity of the main terms. The total error is at most $C\lambda^{-C}(1+\log N)Mh^3/\ell=o(1)$.

Use the common block times of [radial §3](radial.md), interpolating the map of the point with velocity $V(z,\theta)$ evaluated at step starts. This amounts to a piecewise integral plus corrections of total variation at most
$$
          C\lambda^{-C}(1+\log N)(M h^3+h^2)/\ell ,
$$
by (V2) and the duration rescaling. Include corrections even at steps of zero duration. The same holds for the second sample while the difference is at most $\lambda/4$. Each interpolated value is within $C\lambda^{-C}h^2$ of its step-start value. On this range the difference of the two velocities is bounded by
$$
       \frac{C}{|e^{i\theta}-z|^2}\left(
             |\text{difference of point images}|+
             |\text{difference of active angles}|+C\lambda^{-C}h^2\right),
$$
using the first sample in the denominator. The two mesh partitions can be refined together. The integral of the coefficient obeys (V9) since time was only shortened. Gronwall's inequality thus costs at most $C e^{CT_0}\lambda^{-C}$. By (V4)–(V5) and the comparison in radial §3 the total discrepancy is at most
$$
         C e^{CT_0}\lambda^{-C}P(1+\log N)^C\ell^{3/4}
                       =o(\lambda).
$$
The order of choices of the small exponents gives the last relation. This closes the estimate by first exit, including individual step endpoints. Indeed at each start a point with margin $\lambda/2$ cannot be cut off during the step since its entire added hull is in the $Ch$-neighborhood of the active boundary point. The bounds are simultaneous over all the tested points since the angle comparison is common.

A second useful observation involves just one block. If $T(u)$ is intact at its start, $T(u+w/8)$ remains intact through its end. Each point has initial margin $\lambda$ and its total motion before losing half the margin is at most $C\lambda^{-C}(\ell+M h^3)=o(\lambda)$ by (V2). Again the hull bound prevents any intermediate loss. This justifies using the scale bounds within the block even at the first approach to a target.

## 3. Success on one side implies success at a slightly easier level on the other

Let $E_j(u)$ be the two-curve visit event to $T(u)$ in the initial chart of sample $j$. For any $|k|\le 30w$ we prove
$$
          P(E_1(k+20w))\le P(E_2(k-20w))+O(N^{-c_2})            \tag{V10}
$$
for some fixed $c_2>0$, in either order of the samples. In particular we need no comparison of the two curves near their entire traces.

Run four phases in the same cyclic order of tips in the two samples. Give the phases the successive target parameters
$$
                         u=k-6w,\ k-2w,\ k+2w,\ k+6w .
$$
Each time grow just the selected tip in both samples, using whole coupled blocks. After each block check if **either** sample made an open test with a newly removed cell center in $T(u)$ during that block. At the first such block finish the phase, leaving this tip fixed from then on. All target checks here use the initial charts. Stop if at a block boundary either gap is below $2d$ or if the comparison fails. Test the gap before entering the next block. Impose also an overall block budget $\lceil (T_0+2)/\ell\rceil$ with $T_0$ as in (V8) made large enough. A failure includes a premature interruption within a block or failure of a comparison estimate. Use chronological checks as in radial §3.

We verify the geometric restrictions on this procedure. At the start of every requested block the domains contain $T(u+w/4)$. Indeed this holds initially. While the stopping cell has not occurred all removed cells miss that set, since even with the mesh rounding they have centers outside $T(u)$. No swallowed component can meet a connected untouched set containing the protected center. In a block with the stopping cell, §2 ensures that $T(u+w)$ is intact all the way through that block. This gives the starting condition in the next phase and ensures the protected core $T(k+10w)$ throughout. In particular (V8) rules out exhaustion of the time budget. These arguments apply also to prefixes up to any interruption, so the scale bound cannot be the first cause of one. The conditional estimates for individual blocks require only the starting condition and the cutoffs. On the good estimates, gaps stay above $d$ within each requested block. All tests are legal by the small-hull bound, with gap at least $d$ up to harmless step errors. The probability of a comparison failure, excluding the gap stop at block boundaries, is at most $N^{-c_3}$ for some fixed $c_3>0$ by [radial §3](radial.md).

At a successful phase end **both** samples must have made an open test of that tip into $T(u-w)$ during the phase. Otherwise the sample failing this weaker test still contains $T(u-w/2)$. This uses the spacing of the phase levels. The earlier phases left this whole set intact. By §2 the other sample still contains $T(u)$, contradictory to removal of a cell centered there. In the actual medial diagram the strand at a tested open bond visits within a bounded number of lattice spacings of its new center by [traces §1](traces.md). This port argument is local and works also in a polygon on the sphere with its protected point at infinity. Therefore completing the four phases implies both visit events at level $k-20w$. Indeed the four strands from the original marks are followed before any two are joined. In the completed configuration the resulting two curves both have these visits. A previously held tip can be adjacent to an old pocket, which is why we use the open tests and place the successive levels farther into the protected region.

It remains to show that a gap stop together with $E_1(k+20w)$ has probability at most $C N^{-c_4}$. At the first such stop, the gaps of **both** samples are at most $3d$, since $P(1+\log N)^C\ell^{3/4}=o(d)$. It suffices to consider the case without earlier comparison failure. All four original strands reaching $T(k+20w)$ implies that the original geometric crossing can be switched by changing bonds only inside $T(k+18w)$. To see this, arrest the four strands on first reaching the intermediate level $k+19w$. Their adjacent banks give primal and dual paths from all four sides. Continue these paths with the all-open or all-closed filling, respectively, in the larger packet. The interior sites reached a full margin inside this packet can be joined in either grid by following radial paths in the target to a central region, using the clearance and mesh estimates of §1. In the exterior use outward rays and a large square surrounding the obstacle, so only finite paths are needed. This is the filling equivalence of [ratio §1](ratio.md) with slack.

The entire packet is untouched in the protected component. The crossing test is preserved for either filling by [peel §2](peel.md), applied successively. Hence each side of the **current** polygon must have an arm to $T(k+17w)$ in the unchanged exterior of the packet, allowing a terminal mesh layer. Indeed in a crossing created by a change inside the packet, take each end up to its first contact with that packet. Do this for both colors. For the dual arm from a free side the part before entering the packet cannot meet the other free side. Such a connection would already fix the crossing result independently of the packet. The target lies in $|z|\le 1-\lambda$ in the current chart by (V7).

Conditional on the joint history at this first gap stop, the remaining sample in each polygon has its ordinary FK law. In particular no condition of future success has been imposed. By the crowded-mark estimate the probability of the necessary arm is at most $C(d/\lambda)^c$, a power of $N^{-1}$. In the reference sample use the tests of [crowd §§1–2](crowd.md) at the small-side midpoint up to radius $\lambda/(2K)$, where $K$ is the constant in (C3). In the exterior use (X1) from [the exterior argument](exterior.md) with exponent $3\nu/4$. The current capacity $A'$ satisfies $A\le A'\le C N$ by (V8), so $3d\le (A')^{-3\nu/4}$ and $(A')^{-3\nu/4}/\lambda$ is bounded by a negative power of $N$. Only one such conditional estimate is required, at a joint stopping time. This proves (V10). The fresh-law assertion uses the block coupling only to generate the finite revealed histories. No unrevealed data are used to choose the next phase or to declare a gap stop.

## 4. Removing the target margin

In the exterior sample we have
$$
             P(E_{\rm ext}(-50w)\setminus E_{\rm ext}(50w))\le Cw .
                                                                    \tag{V11}
$$
Indeed in this difference there is a marked curve reaching the smaller physical square boundary but staying inside the larger square. Its endpoints are within $O(A)$ of the origin. Choose a visit realizing its maximal square norm, and a side in whose normal direction that value is attained. Place centers at spacing $wD$ along that side of the larger square, a few mesh steps outwards. Within $CwD$ of some such center the curve has two passages to distance $D/8$, in the inner half-plane. The passages are disjoint in the resolved medial picture and oriented in opposite radial directions. To be explicit, orient the curve with the primal bank on its left. Take a last incoming and first outgoing traversal around the selected visit. In the half-annulus these two traversals have opposite orientations, so the two outside banks have one color and the intervening bank the other. The three bank paths are disjoint after trimming a fixed factor at the two rims. Indeed each bank can be followed immediately next to its traversal, through cell centers on the corresponding side. A shared site of the two outside paths would connect different strips without crossing an intervening traversal. Taking the half-plane boundary with the stated outward slack keeps these paths inside it. The argument works at square corners as well.

By [DMT Proposition 6.6, (6.7)](https://arxiv.org/pdf/2007.14707#page=26) this three-arm event in a half-plane has full-plane probability at most $Cw^2$. A fixed-ratio buffer about each such region lies inside the original domain, since $A/D\to0$, so mixing gives the same upper bound up to a constant. Sum over $O(1/w)$ centers. All these estimates allow bounded changes at the mesh level. In particular the packet and curve versions are squeezed between the same events with an extra margin $w$, by the bank and filling argument.

Finally let the reference mesh tend to zero at fixed $N$. The full two-curve convergence in the regular disk gives the continuum law in (V6). For clarity, use (V10) with $k=-21w$, taking the reference sample first. The probability of the continuum event at zero is at most the liminf of the reference probabilities at $-w$ by the open-set inequality for visits to the interior of this larger target. These probabilities are bounded above by the exterior one at $-41w$ plus the power error. In the opposite order use $k=21w$. The limsup of the reference probabilities at $w$ is bounded above by the continuum probability at zero by the closed-set inequality. This bounds the exterior probability at $41w$ from above by the continuum probability plus the power error. Apply (V11). No assumption about atoms at tangencies of continuum paths is needed. This proves (V6).
