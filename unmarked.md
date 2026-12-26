# A power error for the full-plane square

We now sharpen the conclusion of [limit §4](limit.md) to
$$
     \pi_4(r_0,R)=C(r_0)R^{-\alpha}(1+O_{r_0}(R^{-\eta})),
     \qquad \alpha=35/24, \quad \eta>0,                         \tag{U2}
$$
for each fixed feasible inner square. The same holds for the edge test. We first use the **qualitative** estimate, including existence, positivity and finiteness of the constant. We will not require a quantitative form of convergence of whole-plane loop ensembles.

## 1. Changing the shape of the small continuum target

Write $p_b(H)$ for the probability that both curves visit $H$ in the unit disk with joint wiring and ordered boundary marks $b$ as in [step §1](step.md). Take the closed unit disk $B$ and the compact set
$$
     Q=\{s e^{i\theta}:0\le s\le \max(|\cos\theta|,|\sin\theta|)\}.
$$
The second shape occurs on inverting the outside of a square. We claim that there is a number $q_Q\in[2^{-\alpha/2},1]$ such that, uniformly in distinct marks,
$$
             p_b(\rho Q)=g(b)\rho^\alpha(q_Q+O(\rho^c)).           \tag{U3}
$$
Indeed the formula with $B$ and constant one is [Zhan's Theorem 1.1](https://arxiv.org/pdf/1806.09663#page=2) applied to each pairing with its limiting weight. The constants for the relative error are uniform. Open and closed disks have the same estimate by monotonicity.

To compare ratios, take two marked lattice disks with radii $t/\rho_i$ and a common center at the midpoint of a fixed edge. Approximate any two given tuples $b_i$ by their respective boundary marks, with the same wiring type. In each experiment use as denominator the event of reaching $t B$, as numerator the event of reaching $tQ$. For instance take the filling tests on the concentric packets of bonds, so the second event implies the first. Then the two ratios differ by at most
$$
                          C(\max_i\rho_i)^c.                     \tag{U4}
$$
Here $t$ is large and both $\rho_i$ are small. This is the coupling in [ratio §3](ratio.md), with one simplification. Given success for the round target, couple the inner flowers identically for as many trials as in (R1). After the first successful coupling the entire inner configuration and the four prescribed sides agree. The two filling tests inside it are identical events in the two samples by the attachment argument of ratio §2. On failure of all trials use the bound one on the discrepancy. In particular there is no microscopic factor $\pi(t)$ in (U4). The comparison constants are independent of the exterior boundary angles.

For fixed $\rho_i$ send $t$ to infinity. By [the disk convergence](chart.md) the two ratios tend to $p_{b_i}(\rho_i Q)/p_{b_i}(\rho_i B)$ at all common continuity radii for the two tests in the respective experiments. Indeed the shapes contain a neighborhood of zero and have positive Lipschitz radial functions. Both visits a little deeper give paths of the two colors that can be continued inside the packet by the extreme fillings, with a fixed positive clearance in scaled units, following radii to the center. A switched crossing conversely forces visits to any slightly enlarged shape by the four strands. This also follows by cutting the medial diagram just before the first bond of the packet, as in [ratio §1](ratio.md). Monotonicity leaves at most countably many exceptional radii. The continuum denominators are positive for sufficiently small radii at each fixed tuple.

Apply (U4) first at a fixed regular tuple and let both radii tend to zero through continuity points. This gives a limit $q_Q$, in the stated range by the two concentric disk bounds. Comparing any tuple and continuity radius to this reference and sending only the reference radius to zero gives (U3) with the claimed uniformity. Squeeze between continuity radii to obtain the assertion everywhere, for either open or closed tests.

Finally [targets §1](targets.md) shows that the image $T(0)$ of the outside of the square of radius $D$ under the initial exterior chart satisfies
$$
        (1-C\rho)\rho Q\subset T(0)\subset(1+C\rho)\rho Q,
                      \qquad \rho=A/D.
$$
Indeed the map after division by $\rho$ moves points of $Q$ by $O(\rho)$, and the same holds for its inverse on a neighborhood. Use the Lipschitz radial function bounded below. Thus (U3) still applies to $T(0)$ after decreasing the exponent if necessary.

## 2. Compare two distant cuts using exactly the same initial exploration

Use the symmetric edge event $J$ and the preparation of [outer §§1–3](outer.md). Set $L=N^{1-\delta}$. Condition on the central edge being open and use **one law of preparation records** for $D=N$ and $D=2N$. Rejected records have zero contribution to both, and the probability mass of the others is $O(\pi(L))=O(L^{-\alpha})$ by the qualitative result. On these records the capacity $A$ is comparable to $L$. Use the same origin $o$ throughout.

Fix the exponents in [the two-visit estimate (V6)](targets.md) first. Take a small $\nu>0$ at most its $\nu_*$ and small enough for [the exterior small-gap estimate (X1)](exterior.md). On records with minimum angular separation less than $N^{-\nu}$, including a zero side, the conditional probability of either test is at most $C N^{-c_1}$ for some $c_1>0$. Indeed the entire target lies in a fixed interior disk for large $N$. Use (X1) with exponent $\nu/2$ and $A\asymp N^{1-\delta}$. Here $c_1$ can be taken independent of sufficiently small $\delta>0$.

On every remaining record the conditional probability for $D$ equals
$$
        q_Q g(b)(A/D)^\alpha
          +O\big((A/D)^{\alpha+c}\big)+O(N^{-c_*})
$$
by (V6) and §1, since $g$ is bounded. The first term scales by exactly $2^{-\alpha}$ on doubling $D$, including the dependence on all four landing positions. Consequently
$$
  |P(J(2N))-2^{-\alpha}P(J(N))|
       \le C L^{-\alpha}
       \big((L/N)^{\alpha+c}+N^{-\min(c_*,c_1)}\big).
$$
Choose $0<\delta<\delta_0$ so small that $\alpha\delta<\min(c_*,c_1)/2$. The right side is then $O(N^{-\alpha-\eta})$ for some $\eta>0$. All scale restrictions hold for large enough $N$ with this fixed choice.

Multiply by $(2N)^\alpha$ and sum on successive doublings from $N$ to infinity. The endpoint at infinity is known by [limit §4](limit.md), so no dependence on the initial dyadic sequence is possible. This proves (U2) for the symmetric edge test. One can first use radii whose doublings avoid all lattice ties, then use monotonicity at distance at most one on either side. The fixed-start comparison (U1) now proves (U2) for each stated inner square, decreasing $\eta$ if necessary. A bounded shift of the outer cut changes this estimate only within its error after taking $\eta\le1$.
