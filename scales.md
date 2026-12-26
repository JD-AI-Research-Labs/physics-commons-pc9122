# Letting the inner square grow

We record two uniform versions of the estimate. Write $J_r$ for the square test with inner radius $r$, $J_e$ for the symmetric edge test of [outer §1](outer.md), and $C_e$ for the leading constant of the latter. For some $\eta>0$ the conclusions are
$$
 \begin{aligned}
 P(J_r(R))&=C(r)R^{-\alpha}\big(1+O((r/R)^\eta)\big),\\
 C(r)&=C_* r^\alpha\big(1+O(r^{-\eta})\big),\quad 0<C_*<\infty .
 \end{aligned}                                                    \tag{U5}
$$
This is for concentric lattice squares, including the usual conventions differing by bounded displacements of the cuts. Take $R\ge C r$ and $r\ge1$ admissible. Use one fixed convention at the inner square in the first estimate, including its position relative to the lattice. Changes in that convention can change $C(r)$. We take standard integer radii, or an equivalent family with finitely many local tests for bounded $r$. The second estimate is as $r\to\infty$.

## 1. Uniformity in the ratio of scales

Take the same round test $A(t)$ as in [ratio.md](ratio.md), with $t$ between $20r$ and $20r+1$ and chosen in general position. For $J_r$ we can use (R1) with error $O((t/L)^c)$, uniformly in $r$. Indeed $J_r$ implies $A(t)$ and after a successful coupling the inner tests are identical. On failure use the bound one as for (U4). The very same change in (R2) gives
$$
            \frac{P(J_r(R))}{P(A(t))}
              =\overline B(J_r,t)+O((t/R)^c),
$$
where $\overline B=(B_++B_-)/2$ uses the two limiting extensions in ratio §3. Start with the unmarked symmetric outer cut. No symmetry of $J_r$ is needed for this averaging. The left side is bounded below by an absolute positive constant by quasi-multiplicativity and fixed-ratio separation. In fact the denominator is at most the ordinary arm probability from a square of radius $2t$ up to bounded changes in the outer cut, and $\pi(r,2t)$ is bounded below. For bounded $r$ use admissibility and finite energy. Thus $\overline B(J_r,t)\asymp1$ on sending $R$ to infinity for each $r$.

For $J_e$ use the original (R2), with $\overline B(J_e,t)\asymp\pi(t)$. Dividing and using [the power estimate at the edge](unmarked.md) proves the first assertion in (U5) with
$$
                  C(r)=C_e\frac{\overline B(J_r,t)}
                                      {\overline B(J_e,t)}.        \tag{U6}
$$
Take the quotient first for sufficiently large $R/r$, then use the constant-factor arm bounds for the remaining bounded ratios. A bounded shift of the outer cut is handled by the estimates at $R\pm O(1)$.

## 2. A self-dual choice of inner cut

For the second assertion use squares centered at the edge midpoint, in general position, with the symmetric medial cut of ratio §1. Both inner tests are invariant under duality followed by a quarter turn, and so is $A(t)$. For these tests
$$
                 \overline B(J,t)=B_+(J,t)=B_-(J,t).
$$
Indeed run the first successful flower experiment of (R2), conditioned on $A(t)$, with the fair choice between the exploration and its rotated dual. On success in the upper half of the trials the two types have the same probabilities. Conditional on the respective type and success the inner extension probabilities are equal by that symmetry. By (R1) they approach the respective $B_\pm$ as $R$ tends to infinity at fixed $t$. Here use the type on the inner flower. Its distance goes to infinity uniformly on these trials. Thus no comparison of a dual domain with a prescribed discretization of a continuum domain is required.

Now use a regular lattice disk of radius $N=r^{1+\delta}$ with joint wiring and four evenly spaced changes, centered at $o$. Let $S\asymp N$ be its conformal radius and $b$ the centered images of its marks. They stay separated. Denote the two marked success probabilities by $P_D(J_r)$ and $H(D)$ respectively. Use (R1) twice at the same $t$. The common denominator cancels and (U6) gives
$$
               \frac{C(r)}{C_e}
                   =\frac{P_D(J_r)}{H(D)}
                              (1+O((r/N)^c)).                     \tag{U7}
$$
This argument takes the $R\to\infty$ limit defining $C(r)$ before choosing the marked experiment separately for each $r$.

## 3. Evaluation from a regular disk

By [the marked power result (Q3)](rate.md) the denominator in (U7) is
$$
                     v_\infty g(b) S^{-\alpha}(1+O(N^{-c})).
$$
The angular factor stays bounded away from zero. For the numerator use [the inward comparison](inward.md). Its absolute error is $O(N^{-c_0})$ with $c_0>0$ independent of sufficiently small $\delta>0$. Use (I1) with the actual tuple $b$. There the comparison target is an ordinary square of radius $r/N$. The conformal radius $S=N+O(1)$ by inclusion between two disks, so replacing $N$ by $S$ in its leading term will cost a relative $O(1/N)$. The same result covers the symmetric rounding here.

Apply (U3) of [the shape comparison](unmarked.md) with $Q$ replaced by the ordinary filled unit square $Q_0$. For clarity, one can first take $Q_0/\sqrt2\subset B$ so the nested test in (U4) applies literally, then rescale. Both the radial clearance argument and the two concentric bounds still apply. Write $q_0>0$ for the coefficient with **unscaled** $Q_0$. Rotation makes no difference since (U3) is uniform and independent of the boundary tuple, and $g$ is rotation invariant. It follows that
$$
              P_D(J_r)=q_0 g(b)(r/S)^\alpha(1+O((r/S)^c))
                                       +O(N^{-c_0}).
$$
Fix $\delta>0$ small enough to have $\alpha\delta<c_0/2$ and to meet the comparison restrictions. The additive error is then a relative power error in $r$. Substitution in (U7) proves the second assertion with $C_*=C_e q_0/v_\infty$. The same estimate follows for the ordinary inner-square conventions by bracketing the events with symmetric cuts at $r\pm O(1)$ and passing to their leading constants. This last bracketing is used for the **large** inner scale only.
