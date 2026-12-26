# A power estimate for the four-point observable

We use [Izyurov's multiple FK–Ising paper, §§2–3](https://arxiv.org/pdf/2003.08735#page=5), abbreviated FK, and [his free-boundary paper, §§1–2 and Appendix](https://arxiv.org/pdf/1404.0239#page=3), abbreviated FB. The estimate below is uniform in the shape of the discrete domain. Its proof uses a second source for the same free arcs, then polarizes the discrete integral. The mixed primitive has **different** levels on the two wired arcs.

## 1. Statement

Use a finite simply connected domain $U$ as in FK §2, with a simple polygon on the dual square lattice of mesh $\delta$. Let $b_1,\ldots,b_4$ be distinct dual vertices in counterclockwise order, with arcs $12,34$ free and $23,41$ wired **together**. In the spin expansion the wired spins are fixed plus. Write
$$
      C=Z_{+-}/Z_{++}\in[0,1],\qquad T=C^2,
$$
where $Z_{+-}$ changes the sign on one wired arc. External pins in this comparison are indexed by their arc even if an exterior site occurs on both arcs. By the Edwards–Sokal expansion $C$ is the probability that the two wired arcs have no connection through the sample, under the together-wired law. Indeed changing one sign retains precisely those bond configurations without such a connection, with the same count of free cluster signs. Internal connections allow identification within each separate wired arc.

Fix $z_0\in U$, $R=\operatorname{dist}(z_0,\partial U)$, $\lambda=\delta/R$ sufficiently small, and a conformal coordinate $\phi:U\to\mathbb D$ with $\phi(z_0)=0$. Write $\xi_i=\phi(b_i)$, $\epsilon=\min_{i\ne j}|\xi_i-\xi_j|$, and put
$$
  x=\frac{|\xi_2-\xi_1|\,|\xi_4-\xi_3|}
           {|\xi_3-\xi_1|\,|\xi_4-\xi_2|}\in(0,1),\qquad
  T_*=\frac{1-\sqrt{1-x}}{1+\sqrt{1-x}} .
$$

At an interior edge midpoint $z$ take the sum of the FK corner observables of Definition 3.1 at two opposite corners of that edge, times
$$
                e^{-i\pi/4}\,2^{-1/4}\sqrt{\pi/\delta} .
$$
Denote this by $\mathcal F(z)$. Here the constant phase uses literally the unit-direction convention for $\eta_a$ printed in FK Definition 3.1. In FB (1.3) the corresponding unit direction is multiplied by $i$ before taking its inverse square root. If starting with the latter convention omit the phase. Multiplication by a fixed phase preserves the martingale property of FK Lemma 3.3, as does summing at two fixed corners while both are available.

For every fixed $0<r<1$, with an absolute $\alpha>0$, we have
$$
   |T-T_*|\le c\epsilon^{-1}\lambda^\alpha,\qquad
   \min_{\sigma\in\{-1,1\}}
   \sup_{|\phi(z)|\le r}
     \sqrt R\,|\mathcal F(z)-\sigma f_{U,b}(z)|
        \le c_r\epsilon^{-2}\lambda^\alpha .                       \tag{P1}
$$
In the second estimate take the mesh sufficiently small depending on $r$ so the tested edges lie in the interior. Here $f$ is the continuum function of FK (3.1)–(3.3), for the start at $b_1$. Explicitly in a half-plane coordinate $w$ with marks $(0,x,1,\infty)$ its square, as a differential, is
$$
           f^2\,dz=
              \frac{-T_*(w-1-\sqrt{1-x})^2}{w(w-x)(w-1)}\,dw .
                                                                  \tag{P2}
$$
The sign ambiguity in (P1) is one sign for the entire compact region of each domain. We do not make a choice of that sign along a sequence of slit domains.

## 2. Two starts on the same polygon

Use the FB convention and sum opposite corner projections for the edge value. Write $L,Q$ for the fields at starts $b_1,b_3$ respectively, with normalization $2^{-1/4}\delta^{-1/2}$ in place of $2^{-1/4}\sqrt{\pi/\delta}$ after the phase adjustment. In particular $\mathcal F=\sqrt\pi L$. To see the normalization directly, the decorated corner factors in FB are constants, one at the source and one at the tested corner. They cancel with the two factors in the boundary-to-boundary normalization of FB Theorem 2.6. Toggling every edge on the source free arc turns the remaining normalizing sum into the even sum of FK Definition 3.1, preserving all weights, as in FK Remark 3.4.

Choose a coherent lift of the outer normal phase along the counterclockwise boundary starting just before the exterior wired corner at $b_1$. At each $b_i$ read the corner pointing to the exterior face incident to the **wired** boundary edge there. Relative to the lifted phase and removing the factor $2^{-1/4}\delta^{-1/2}$, the values, up to a global sign in each row, are
$$
  \begin{array}{c|rrrr}
      & b_1&b_2&b_3&b_4\\ \hline
   L&-1&1&C&C\\
   Q&-C&-C&-1&1
  \end{array}                                                     \tag{P3}
$$
Here are details on the signs and endpoint convention.

* By the exterior normal rule FB (1.7), (2.3), the sign is constant when lifting from the source counterclockwise. Passage through a full turn changes the lift's sign. Each source sits just **after** its wired corner, toward the free edge. Relative to the common lift the sign therefore changes just after the column of that source. This gives (P3). The magnitudes on the same free arc as the source are one by toggling a free interval. For the other arc the odd endpoints in the low-temperature expansion impose opposite assigned signs on the wired parts, giving $C$. Equivalently assign an arbitrary constant sign to each free arc while constructing the expansion and toggle along it to move an endpoint from one end to the other.
* To implement the source at a vertex even when it has just one exterior corner, insert a distinct short exterior leaf in the sector between the wired corner and the first free edge. Give it the source factor, which cancels. Its direction is immaterial up to sign by the winding definition, since a small change of its angle changes the initial turning and the normal phase by cancelling amounts. This is the outer-normal convention of FK Remark 3.2. The lift rule can also be seen by rounding the exterior boundary, inserting the two leaves at their distinct positions and closing a noncrossing path along the outside. Its total turning is a full turn. This works also when both leaves occur at one vertex, in which case both leaves together require even ordinary degree there. At a test corner adjacent to a wired edge the projection proof of FB Lemma 1.3 still applies. The short move from the corner to that edge does not pass over the extra leaf. The same holds for the free-edge bijection (1.9) on the interior side. Thus no singularity is placed at a wired edge or at an interior test.

Choose signs as displayed. For any one of $G=L,Q,L+Q$ use the primitive
$$
                   H_G^\bullet(v)-H_G^\circ(u)
                          =\sqrt2\,\delta\,|G(q)|^2                \tag{P4}
$$
at a dual vertex $v$, adjacent face $u$ and their common corner $q$. As in FB (1.10)–(1.13), projections imply zero circulation, and along a dual lattice edge $e$ from $v$ to $v'$ in the bulk
$$
             H_G^\bullet(v')-H_G^\bullet(v)
                  =\operatorname{Im}\{G(e)^2(v'-v)\}.
                                                                  \tag{P5}
$$
All projection relations used here are real-linear and hold also for $L+Q$. Opposite corners are on orthogonal lines, so their sum gives exactly the reconstructed edge field. Along a free arc the vertex primitive is constant by (1.9). Along a wired arc the exterior face primitive is constant by the equal magnitudes of consecutive exterior corners at each wired vertex. This includes the sum since for both summands the same lift continues through each unmarked wired vertex. Attach exterior values per incidence, without identifying across slits. Formula (P4) gives the jump from a wired level to its adjacent free level as the square of the corresponding entry in (P3), or the square of their sum.

Set the level on $41$ to zero and put $H_M=(H_{L+Q}-H_L-H_Q)/2$. In contour order the levels are
$$
 \begin{array}{c|cccc}
       &12&23&34&41\\ \hline
 H_L & 1&0&T&0\\
 H_Q & T&0&1&0\\
 H_M & C&2C&C&0 .
 \end{array}                                                       \tag{P6}
$$
For example $H_{L+Q}$ has levels $(1+C)^2,4C,(1+C)^2,0$. Exterior levels at either end of each arc agree with this prescription.

## 3. The two harmonic bounds

For each of $G=L,Q,L+Q$ we have a subharmonic vertex primitive and a superharmonic face primitive, with the modified conductances of FB Lemmas 1.5 and 2.3. We spell out the local verification for the sum, since the argument must accommodate unequal wired levels.

At a face list its four corners counterclockwise, writing the corner values as $u_j$ times their lifted unit directions, so $u_j$ are real and $u_5=-u_1$. The successive unit directions have ratio $e^{-i\pi/4}$. For a side with adjacent corners $j,j+1$, the projected edge field has squared modulus
$$
                      2(u_j^2+u_{j+1}^2-\sqrt2\,u_j u_{j+1}).
$$
Hence the increment of the face primitive across that side in units of $\sqrt2\,\delta$ is
$$
                   -u_j^2-u_{j+1}^2+2\sqrt2\,u_j u_{j+1}.         \tag{P7}
$$
This follows by subtracting the squared edge modulus from the sum of the two squared corner moduli, using (P4) and the orthogonal pairs. On a free boundary side $u_j=u_{j+1}$ by FB (1.9). Assign the free vertex level to the missing neighbor. Its increment with weight $c_b=2(\sqrt2-1)$ agrees with (P7). Summation gives a nonpositive answer by $\sum u_j u_{j+1}\le\cos(\pi/4)\sum u_j^2$, from the eigenvalues of the shift with antiperiodic endpoint.

At a dual vertex with no incident free edge the same calculation has opposite sign. For each missing direction the two intervening exterior corners have equal lifted coefficients by the wired rule, so the missing increment with weight $c_b$ and wired level again agrees. Sum to obtain a nonnegative answer. At vertices on the free arcs, including the marks, the prescribed vertex levels themselves are used. A missing directional edge is treated as an exit in this calculation even when a lattice vertex at its far end belongs to another part of the boundary. All other directional weights are one. This proves both inequalities. It uses no subharmonicity of the mixed primitive itself.

Consequently $H_G^\bullet$ is bounded above by the expectation of the boundary levels for the corresponding killed vertex walk, and $H_G^\circ$ is bounded below by the analogous face-walk expectation. The walks exit almost surely since the domain is finite and an exit is accessible from each state. In the vertex walk stop immediately on reaching a free vertex. Use the prescribed levels also at missing edges, with an exit point at the boundary incidence. For the face walk stop on every attempted exit, with weight $c_b$ for a free crossing. The weights can be implemented by proposing usual simple random walk directions and holding in place on rejection of a weight $c_b$ move. By (P4) the lower bound on each incident face is a lower bound at the vertex, and conversely for the upper bound. In particular all these primitives are in $[0,4]$.

## 4. A quantitative harmonic-measure comparison on a rough polygon

We give details of the uniform estimate needed for either walk. In this section scale $R$ to one, so the mesh is $\lambda$. Constants are uniform for starting points in a fixed smaller conformal disc. Use boundary values bounded by four and constant on the four arcs, with either adjacent value allowed at each marked point. If $h$ is the continuum harmonic extension, then the expectation of the discrete exit value at a starting site $z$ is
$$
                               h(z)+O_r(\lambda^{c})               \tag{P8}
$$
for some absolute $c>0$. The estimate is independent of the mark spacing. We give the auxiliary facts and proof below. Exponents denoted $c$ may decrease.

**Annular bounds.** Brownian motion or either walk started within distance $l$ of a fixed boundary point $p$ has probability at most $C(l/d)^c$ to get out to distance $d$ from $p$ before exit, for $\lambda\le l\le d$ (no mesh condition for Brownian motion). For the proof use separated annuli about $p$. At each scale $s$ larger than a fixed mesh multiple, on first reaching radius $s$ there is fixed positive probability for unrestricted Brownian motion or simple random walk to trace a loop surrounding $p$ before reaching $8s$. For example follow a circular route at radius $3s$ in tubes of width $s/10$, first making a radial passage from inside to outside this tube, then returning along the circle and making a transverse passage through the radial one in the same small rectangle. The crossing forces a closed portion winding around the center. One can choose overlapping open tubes with slack at the two passages. Brownian full support and the ordinary planar invariance principle give the bound uniformly by scaling and compactness of the starting directions. Lattice paths on the same square grid that cross have a common vertex. No such loop can stay in the closed Jordan polygon, since points of its exterior lie arbitrarily close to $p$. For either walk, until the first stop or first proposed missing edge we have exactly simple random walk. The first proposed missing edge kills with probability at least $c_b$. This proves a uniform killing probability on the annulus. Iteration with the Markov property gives the claim, also for the walks along narrow slits. The same proof in reversed spatial scale bounds the chance for Brownian motion from $z_0$ to reach a $d$-neighborhood of a boundary point before exit by $C d^c$ for $d<1/4$. Here use successive inward annular attempts, with the loop made before the next smaller radius is reached.

**Angles at the wall.** A connected curve in $\overline U$ contained in $B(p,d)$ has image diameter at most $C d^c$ under $\phi$, for $p\in\partial U$. The same statement holds for a compact connected set. To see it first use a set in the open domain. Put $\zeta=\phi(y)$ at an arbitrary point of the set. By the Koebe estimates
$$
      1-|\zeta|\le C\sqrt d,\qquad
      \phi^{-1}(B(\zeta,c_1(1-|\zeta|)))\subset B(p,C d)
$$
for a small absolute $c_1$. Indeed the first follows from the lower distortion bound on the derivative of $\phi^{-1}$ and the quarter theorem, and the second from distortion on the indicated disc. For $l=1-|\zeta|$ small, Brownian motion from zero in the unit disc has probability at least $c_2 l$ to hit this small disc and exit within angular distance $C_2 l$ of $\arg\zeta$. Use uniform angle at first reach of radius $|\zeta|$, then the disc Poisson kernel. Take disjoint angular intervals of these radii covering the angular projection after fivefold enlargement. The corresponding events are disjoint by their exit angles, and all require hitting $B(p,Cd)$ in physical coordinates. Conformal invariance and the preceding inward bound give an angular projection of total length at most $C d^c$. The projection is connected, proving the diameter assertion. For sets in the closure first pull the image radially into the disc by factors tending to one and use continuity of the closed-disc map. This argument requires connectedness on the actual polygon, without any exterior identification.

**Exit comparison.** Let $l=\lambda^{1/4}$, $d=\sqrt l$, $M=\lambda^{-1/8}$. Stop at the first approach within $l$ of the wall or on leaving $B(z_0,M)$. The latter exit costs $O_r(M^{-c})$ in probability by the outward annular bound about a nearest boundary point to $z_0$. Here starting locations are within bounded distance of $z_0$ and at positive distance from the wall by Koebe, with constants depending on $r$. Up to the stop use ordinary simple random walk. Every bounded harmonic function of norm at most four changes in expectation by at most
$$
                       O(\lambda^2 M^2/l^4)
$$
by this stopping time. Indeed the error of one step is $O(\lambda^4/l^4)$ by Taylor expansion and interior derivatives, and the mean stopping time is $O(M^2/\lambda^2)$ by the squared-distance martingale.

At a near-wall stop $y$, project $\phi(y)$ radially to the unit circle. Its distance to the circle is $O(\sqrt l)$ as above. With probability at least $1-C(l/d)^c$ the remaining walk stays within $O(d)$ of a nearest wall point until exit. Join the lattice steps inside the polygon including the last boundary incidence. The angle estimate then puts the exit within $C d^c$ in angle of the projection. Use the same estimate with the segment to the wall in the case of a modified exit. For any mark, the chance that the projection at stopping lies within
$$
                       \eta=C'(d^c+l^{1/4})
$$
of its angle is $O_r(\eta+M^{-c}+\lambda^2M^2/l^4)$. Indeed apply the same Taylor estimate to harmonic measure of the arc of radius $2\eta$ about that angle. Its value at the stopped point is bounded below by a positive constant on this event, by the Poisson kernel. Its value at the start is $O_r(\eta)$. Off the four exceptional arcs, the discrete exit has the local boundary value except on the excursion event, and $h(y)$ differs from that value by $O(\sqrt l/\eta)$ by the Poisson kernel. Taking $C'$ large and using the stopped estimate once more proves (P8). All displayed errors are bounded by positive powers of $\lambda$.

With $h_G$ the harmonic extension of the levels of $H_G$, (P4), (P8) and the two inequalities of §3 now give
$$
                       H_G^\bullet,H_G^\circ=h_G+O_r(\lambda^c)
                                                                  \tag{P9}
$$
throughout each smaller conformal disc. Neighbor displacements give an additional $O_r(\lambda)$ in this argument by interior derivatives. Subtraction gives (P9) also for $H_M$.

## 5. Derivatives and the rank-one identity

Continue with $R=1$. [Chelkak and Smirnov, Theorem 3.12](https://arxiv.org/pdf/0910.2045#page=26) applied in interior squares to the bounded primitives gives
$$
          |G(e)|\le c_r,\qquad
          |G(e)-G(e')|\le c_r\lambda
$$
for adjacent medial points on a smaller conformal disc. This uses the s-holomorphic **edge** fields, as in the application in FB after Lemma 1.6. Take differences of (P9) on straight horizontal and vertical lattice segments near the test edge, of length $\rho$ of order $\lambda^{c/2}$ with $0<c<1$ the exponent in (P9). Use (P5) and this Lipschitz bound along each segment. The error in the slope relative to the smooth harmonic derivative is $O_r(\rho+\lambda^c/\rho)$ by interior derivatives. Horizontal differences give the imaginary part of $G^2$, vertical ones its real part. Thus, writing $\mathcal D=2\pi i\partial_z$,
$$
    \pi L^2=\mathcal D h_L+O_r(\lambda^c),\qquad
    \pi Q^2=\mathcal D h_Q+O_r(\lambda^c),\qquad
    \pi LQ=\mathcal D h_M+O_r(\lambda^c)                          \tag{P10}
$$
with a possibly decreased $c$. The last identity uses the estimate for $L+Q$. The three continuum quantities satisfy the product identity up to $O_r(\lambda^c)$ since $(LQ)^2=L^2Q^2$ exactly. We may evaluate this comparison at $z_0$ by taking a nearest edge. Passing to the unit disc coordinate there costs a bounded factor.

Write $A,B$ for $\mathcal D$ of harmonic measure of $12,34$ respectively, and $M$ for the derivative under $\mathcal D$ of the extension with arc values $(1,2,1,0)$. These coefficients transform as differentials under holomorphic changes of coordinate. In the half-plane coordinate with marked points $(0,x,1,\infty)$,
$$
       A=\frac1{w-x}-\frac1w,\qquad B=-\frac1{w-1},
       \qquad M=\frac1{w-1}-\frac1{w-x}-\frac1w .
$$
For instance the harmonic measure of the first free interval is $\pi^{-1}\operatorname{Im}\log((w-x)/w)$. By (P6) an elementary identity gives
$$
  (\mathcal D h_L)(\mathcal D h_Q)-(\mathcal D h_M)^2
    =(A+TB)(TA+B)-TM^2
    =AB\big((1+T)^2-4T/x\big).                                    \tag{P11}
$$
In the unit disc coordinate $\zeta$, $A=1/(\zeta-\xi_2)-1/(\zeta-\xi_1)$, with the analogous formula for $B$. Therefore $|AB|\ge\epsilon^2$ at zero. From (P10)–(P11),
$$
               |(1+T)^2-4T/x|\le c\epsilon^{-2}\lambda^c.
$$
The two roots are $T_*$ and $1/T_*$. For $T\in[0,1]$ its distance to the smaller root is at most its distance to the larger one. This proves the first assertion of (P1) with a smaller exponent.

Expansion of $A+T_* B$ gives (P2). It is the square of the FK continuum field. In the representative with four finite ordered marks, its numerator over $\prod(z-b_i)$ has a double zero on the second free arc, and the residues of the poles are $-1,1,-T_*,T_*$. Thus the linear numerator of its square root changes sign between the last two marks, with the equal magnitudes after removing the two corresponding square-root singularities as in FK (3.2). The sign can be fixed at $b_1$ by FK (3.3). These characterizing equations and covariance give the assertion. This argument also allows a zero at infinity by conformal transport.

In the disc, that numerator of the **square** has the form $d(\zeta-\xi_*)^2$ for some $\xi_*$ on the unit circle. Its value at $\xi_1$ has modulus $\prod_{j=2}^4|\xi_1-\xi_j|$ by the residue. Hence $|d|\ge\epsilon^3/4$. Koebe distortion then gives $|f_{U,b}|\ge c_r^{-1}\epsilon^{3/2}$ on compact subdiscs in the scaling $R=1$. Meanwhile (P10) and the first assertion of (P1) give
$$
              |\mathcal F^2-f_{U,b}^2|\le c_r\epsilon^{-1}\lambda^c .
$$
Thus the pointwise distance to the closer choice of sign is at most $c_r\epsilon^{-1/2}\lambda^{c/2}$. If this is less than a sufficiently small multiple of the lower bound on $|f|$ on a slightly larger subdisc, the choice is common throughout. Indeed test edges are connected by medial paths in the larger subdisc using the uniform physical buffer, and both fields change by $O_r(\lambda)$ between neighbors. The derivative bound for $f$ here follows by Cauchy's estimate applied on another larger subdisc, using the boundedness of $A+T_*B$ there. If the smallness condition fails, $\epsilon^{-2}\lambda^{c/2}$ is bounded below by a positive constant depending on $r$ and the uniform field bounds suffice. This proves (P1), restoring the factor $\sqrt R$ by scaling.
