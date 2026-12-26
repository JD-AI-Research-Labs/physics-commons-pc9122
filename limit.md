# Summing the local error with survival weights

Use the notation of [the short step](step.md) and [inner extensions](ratio.md). Write $H(D)$ for the probability that the edge $e$ at the center $o$ is pivotal for the geometric wired-side connection, with joint wiring for the measure. Write $S=S(D)$ for the conformal radius at $o$ in lattice units and $\pi(s)$ for the critical full-plane alternating four-arm probability from a fixed microscopic scale to $s$. Throughout, balls called disks are Euclidean.

## 1. Qualitative comparison of the angular profiles

Take reference quads $D_s$ which are ordinary squares centered up to bounded rounding at $o$, with marks at their four corners, scaled with $S(D_s)=s+O(1)$. Write $g_0>0$ for the unit-disk angular value in this reference limit, and set
$$
             v(s)=s^\alpha H(D_s)/g_0,\qquad \alpha=35/24 .
$$
By buffered mixing and separated-arm extension, $H(D_s)\asymp\pi(s)$. We first prove
$$
 \frac{H(D)}{v(s)s^{-\alpha}}
              = (S/s)^{-\alpha}g(D)+o(1)
                  \quad (s\to\infty,\quad c\le S/s\le C),          \tag{L1}
$$
where $g(D)$ uses the images of the marks in the centered disk. The error is absolute and uniform. In particular $v(us)/v(s)\to1$ uniformly for $u$ in compact subintervals of $(0,\infty)$.

Take first sequences with converging distinct images of the four marks and $S/s$ converging to a positive constant. Use the same inner disk of radius $t=\lambda s$ in both experiments. By (R1), the ratios of the respective pivotal probabilities to the probabilities of reaching that disk agree to relative error $O(\lambda^c)$. All domains include a fixed multiple of the $s$-disk by Koebe's theorem. For fixed small $\lambda$, the outer test is the two-curve visit of [ratio §1](ratio.md). Map to centered disks. The image of the small target lies between disks of radii
$$
                  (\lambda s/S)(1\pm C'\lambda)
$$
by interior distortion, with bounded rounding absorbed for sufficiently large $s$. Use [the disk-coordinate form](chart.md) of [Izyurov's convergence](https://arxiv.org/pdf/2003.08735#page=3) for the four alternating arcs, including the pairing law. The test only asks about visits in a compact interior disk. For upper and lower bounds one may enlarge or shrink the radii once more by $O(\lambda^2)$ and apply convergence using open and closed visit events. Now [Zhan's estimate](https://arxiv.org/pdf/1806.09663#page=2) gives the two limiting probabilities to relative error $O(\lambda^{c'})$ as
$$
              g(D_{\rm lim})(\lambda s/S)^\alpha
                     \quad\text{and}\quad g_0\lambda^\alpha
$$
with limiting ratios of the scales understood. Sending $\lambda$ to zero proves (L1) on such sequences. If marks approach collision use [the crowded-mark bound](crowd.md), comparability of $\pi(S)$ and $\pi(s)$, and the vanishing of $g$. Subsequence compactness now proves the uniform assertion. Substitution of $D_{us}$ gives slow variation.

We will use
$$
     \pi(s)\asymp s^{-\alpha}v(s),\qquad
     C_\nu^{-1}s^{-\nu}\le v(s)\le C_\nu s^\nu
                                      \quad\text{for all }\nu>0.    \tag{L2}
$$
The second assertion follows by doubling. Thus no prior estimate of the interior exponent from a single interface is being assumed.

## 2. Iterating the discrete approximation

Start in $D_R$, $R\ge4s$, and perform the steps of [step §3](step.md), with the powers $b,\theta$ chosen there. Use stages with target distances $u=R/16,R/16^2,\ldots$ as long as $u>s$, followed by $u=s$. In each stage run the following procedure with just two tips.

1. Grow from $b_1$ until it comes within physical distance $u$ of $o$. Stop the current short step early on reaching that distance, testing after every elementary update. Skip this part if already within range.
2. Hold that mark fixed and do the same from $b_3$ (cyclically shift labels by two).

Stop the entire procedure if $\Delta\le S^{-\theta}$ after any short step, including an early one. Otherwise finish all the stages. Write $D_*$ for the terminal state. The [bond rule](peel.md) leaves the three other marks physically unchanged during each step. Throughout a stage we have $S\asymp u$. Indeed the initial square contains a disk of radius $cR$, and no cell peeled so far comes within $u-O(1)$ of $o$. A connected inner disk missing that cell cannot be swallowed. For the upper bound there is always a mark other than the growing one at distance $O(u)$, so use Koebe's theorem.

Conditionally on entry, the expected number $N$ of steps in the stage is at most $C u^{2b}$. Sum the lower bounds for the conditional mean decrease of $\log S$ at the end of [step §3](step.md). The sum of the expected early stopping probabilities is at most two, by the bound on actual early stops. Thus the bounded total decrease dominates $c u^{-2b}(N-2)-C u^{-2b-b/2}N$. Work at large enough $s$. This argument can first be made with any truncation. No step can run out of legal moves before its stop, since the elementary updates preserve the other marks in the small chart neighborhood regime and the whole procedure tests distinct bonds in a finite domain.

A useful bound on the chance of entering a stage is
$$
           \Pr(\text{enter stage } u)\le C\pi(u,R)
                                  \le C'\pi(R)/\pi(u).            \tag{L3}
$$
Here entry means **still having four marks**, not necessarily well separated. We give the geometric justification below. This survival factor is essential in summing the absolute errors. The exact pivotal martingale gives $H(D_R)=E H(D_*)$. The short-step estimate (S5) and (L3), summed over the above scales $u$, give
$$
     |G(D_R)-E G(D_*)|
       \le C\pi(R)\sum_{u} u^{-b/2}/v(u)
       \le C'\pi(R)s^{-b/4}.                                       \tag{L4}
$$
At a stop for small $\Delta$ in a stage of scale $u$, the contributions of $H$ and $G$ are bounded using (C1), $g\le C\Delta^\zeta$, and (L3). Thus their total over such stops above $s$ is at most $C\pi(R)s^{-\gamma}$ for some $\gamma>0$, using (L2) with sufficiently small $\nu$.

On the remaining stops $S(D_*)\asymp s$. The uniform comparison (L1) shows
$$
             H(D_*)=v(s)G(D_*)+o(\pi(s)).
$$
The total probability of these stops is at most $C\pi(R)/\pi(s)$ by the entry estimate. Combining and using (L2) to absorb factors of $v(s)$ multiplying power errors yields
$$
                 H(D_R)= v(s)G(D_R)+o_s(1)\,\pi(R)
                         \quad\text{uniformly for }R\ge4s .        \tag{L5}
$$
Since $G(D_R)=(g_0+o_R(1))R^{-\alpha}$, this gives $v(s)/v(R)=1+o_s(1)$ uniformly there. By comparing any two large arguments to one larger than four times both, $\log v(s)$ is Cauchy. It has a finite real limit. Write $v_\infty\in(0,\infty)$ for the limit of $v$.

## 3. The survival estimate

Except for a bounded ratio $R/u$ (where the estimate is immediate), at stage entry both $b_1$ and $b_3$ are within $16u$ of $o$, since both reached the preceding target. **Each tip gives two actual arms** up to a bounded terminal distance. Here is why.

At $b_1$ the first free edge of $12$ is part of the original free boundary or a closed bond in dual representation, connected by such edges to $12$ of the original boundary. Across the last wired edge of $41$ there is either an original pin or a removed cell with center connected to the original $41$ by tested open bonds. These witnesses apply to the entire respective sides, with the corresponding assertion at $b_3$ for $34$ and $23$. This holds by induction. A closed update extends the dual path at its endpoint. An open one attaches a new cell center to the existing primal tree and makes just the new contacts to this cell wired. A boundary edge retained with its old status keeps its witness, even if the boundary has moved past part of a witness path.

The two families of open trees have disjoint vertices since each new vertex was in the remaining polygon. The two dual witnesses cannot meet either. A dual crossing on the tested closed bonds between the two original free sides would exclude a primal crossing, whereas filling **all remaining** bonds open gives a crossing by connectivity of the polygon and [preservation of the geometric event](peel.md). The two colors cannot cross. Thus following the four witnesses from the original sides and trimming their inner ends just outside the target neighborhood gives four alternating arms in the original square. Alternation follows from the order on the original boundary and disjointness. In particular these arms cross a square annulus between radii $C u$ and $cR$ strictly inside the initial domain. Buffered mixing, quasi-multiplicativity and fixed-ratio extension give (L3). This is why one cannot just run an arbitrary single interface until the conformal radius drops.

## 4. Returning to the unmarked square

For fixed inner square test $J$ and outer square of size $R$ use (R2) at $t=\lambda R$ with fixed small $\lambda$. At this point we only need **qualitative** convergence for the full-plane event of crossing the annulus between the two macroscopic cuts. We spell out the limiting argument since there is no quantitative interface-convergence assumption.

In a fixed large wired box the loop convergence of [Kemppainen and Smirnov, Theorem 1.1 and §1](https://arxiv.org/pdf/1609.08527#page=3) implies convergence of the probability of four alternating arms between generic cuts. Indeed four alternating arms are equivalent, up to bounded terminal layers, to at least four medial traversals. The arms give four separating interfaces. Conversely the strips between consecutive through strands carry paths on their banks in alternating colors: a strip has the same bank color on both sides, since the nonthrough excursions based on either rim cannot separate its two sides along a through passage. Equivalently cut the strip across from one through side to the next. Each intermediate nonthrough arc has even crossing parity, so the bank colors agree. Follow a bank along each strand, trimming both rims by a bounded lattice amount. These paths can be taken disjoint as they are separated by the intervening strands.

Here is a detail about multiplicities in this use of convergence. Even with the Hausdorff metric on **sets** of unparametrized loops in [KS §1.4.3](https://arxiv.org/pdf/1609.08527#page=11), no two distinct discrete loops can converge to the same macroscopic CLE loop with positive probability. Each nontrivial CLE loop surrounds an open pocket of nonzero winding (equivalently use the loops surrounding points in the nested exploration). Thus it suffices to rule out two such approximants both surrounding one fixed closed rational ball $B$ of positive radius away from the limit trace. Indeed winding about its center is stable and the whole ball can be taken strictly in the pocket. The discrete loops would then be nested.

Reveal the successive loops surrounding $B$ from outside, stopping when no loop surrounds the whole ball. One may expose the configuration exterior to each such loop including its banks. Outermost status is determined there. Equivalently sum over deterministic choices of the successive outer contours, requiring no intervening surrounding contour on their outside. Inside the last contour its inner bank is connected, giving a wired boundary for that color and free boundary for the other color by the FK domain Markov property. The number of these loops is tight, since at each step with probability at least $c(B)>0$ the wired color connects from the half-ball to that bank, preventing a further surrounding loop. Use a full-plane path in that color from the half-ball to outside the fixed overall box, stop at first contact, and use RSW and wired domination. This gives a geometric tail.

Select a point of the last exposed loop measurably from that loop. A further loop surrounding $B$ within Hausdorff distance $\eta$ of the exposed loop gives a path of the **free** color from within $2\eta$ of the selected point to distance at least a fixed fraction of the radius of $B$, for mesh sufficiently small. Follow its bank of that color, even if other loops are present. This path uses no exterior identification. Its conditional probability is $O_B(\eta^c)$ by domination by the full-plane law in that color and the one-arm bound from RSW. A union bound with the geometric tail, followed by $\eta\downarrow0$, rules out the duplication. Formally one may couple any subsequential set limit almost surely and apply this estimate to the event of duplicates arbitrarily close at a given mesh, first for a fixed rational ball and then taking the countable union for possible limiting pockets. In such a coupling matching of the finitely many macroscopic loops holds in probability, at diameter cutoffs with no atom. For the last assertion one can first cover all the finitely many limiting loops by their winding tests on a finite list of balls with probability $1-\varepsilon$, then let $\varepsilon\downarrow0$.

For generic radii traversal counts stabilize under matching of loops of positive diameter. Use one radial coordinate for the inner circle and maximum norm for the outer square. Avoid level sets of local extrema of the two continuous functions along loops. There are only countably many such values almost surely. Visits then persist with slack, and spurious traversals would have limiting parameter intervals of positive length between the levels by uniform convergence and the positive distance between the cuts. Consecutive traversals meeting at a common level can be separated by a visit strictly beyond it. Only finitely many loops of diameter above a fixed positive threshold matter. This gives convergence for almost every pair of cut sizes, simultaneously for countably many outer wired boxes. Full-plane probabilities are approximated uniformly as the box size grows by critical spatial mixing ([DM §2](https://arxiv.org/pdf/2011.15090)). To obtain a fixed ratio $\lambda$ choose a generic pair $(\lambda d,d)$ and use mesh $d/R$; this works for almost every $\lambda$ by Fubini, which suffices. Bounded shifts of the center do not affect that convergence. The same argument applies to two circular cuts or two square cuts.

It remains to identify the large-$t$ behavior of the two extensions in (R2). For $J=e$ the marked reference of type $+$ gives, by (R1),
$$
      B_+(e,t)=(1+O(\lambda^c))
                \frac{H(D_{t/\lambda})}{P_{D_{t/\lambda}}(A(t))}.
$$
Use (L5) and the two-visit estimate from §1, first letting $t\to\infty$ at fixed $\lambda$ and then $\lambda\downarrow0$. This gives $t^\alpha B_+(e,t)\to v_\infty$. Type $-$ gives the identical limit by a quarter turn and planar duality about the edge midpoint, which send the marked dual edge back to $e$. The two terminal arcs in the dual have the other identification. Equivalently one can take regular dual squares in (R1), absorbing bounded outer layers by the same four-marked convergence. For any fixed admissible inner test $J$, the ratio $B_\pm(J,t)/B_\pm(e,t)$ is a constant independent of all sufficiently large $t$. Indeed by definition it is the limit of $P_D(J)/P_D(e)$ as the corresponding marked source recedes, with the shared denominator $P_D(A(t))$ canceling. The constant is positive and finite by §2 of the ratio argument.

Consequently $t^\alpha(B_+(J,t)+B_-(J,t))/2$ tends to a strictly positive finite constant. By (R2), at each sufficiently small generic $\lambda$ the limsup and liminf of $R^\alpha P(J)$ are within relative error $O(\lambda^{c'})$ of the same quantity. Both are positive and finite by (L2), the convergence of $v$ and separation. Letting $\lambda\downarrow0$ proves the claimed limit for symmetric outer cuts. The usual integer square centered at a vertex and any bounded terminal rounding at the **outer** rim are squeezed between these cuts of radii $R-C$ and $R+C$ with the same inner test, so have the same limit.
