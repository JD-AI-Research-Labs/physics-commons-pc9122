# A power estimate for marked pivotal probabilities

The exponent $\alpha$, continuum visit coefficient $G$, edge-pivotal probability $H$ and amplitude $v_\infty$ are as in [step.md](step.md) and [limit.md](limit.md). This additional result gives a power rate for **marked** outer data. Its proof uses the qualitative theorem already proved there.

There is an absolute $\eta>0$ such that at conformal radius $R$,
$$
             H(D)=v_\infty G(D)+O(R^{-\alpha-\eta})             \tag{Q3}
$$
for arbitrary alternating four-marked polygons with the joint wiring convention. The error is absolute in the angular profile. In particular at fixed angular separation the relative error is a power. The bulk square-annulus question without an imposed outer wiring has a different terminal step.

## 1. Sampling the last scales under pivotality

We first compare any two initial quads of conformal radii $R_1,R_2\ge s$, both satisfying the fixed separation bound $\Delta\ge c_*>0$ in their respective centered disks. Mark the same edge $e$ in lattice coordinates. Constants in these comparisons may depend on $c_*$. Use $\pi(r)\asymp r^{-\alpha}$, obtained in [limit.md](limit.md). Each initial $H$ is comparable to $\pi(R_i)$ by (L1).

Use [the iteration of (L3)–(L4)](limit.md) down to target size $t=\lfloor s^{1/4}\rfloor$, with these changes:

* Use **all four** tips in cyclic order in each stage. The first target has size comparable to $R_i/16$ and the remaining ratios are as before. Use the stopping convention of [the trace comparison](traces.md), stopping each tip on the first opening into the target diamond. Use the same lattice center at all stages. Choose successive integer targets with ratio between $2$ and $16$ throughout, so each new target is fresh. For example start at $t$ and double outward to the largest such integer below $R_i/8$, then reverse this list. The starting square in (L3) can be replaced by any initial polygon of this radius. All subsequent survival estimates use annuli strictly inside its Koebe disk.
* Test the same small-separation stopping rule with exponent $\theta$ as in (S5), including after a truncated step. Stop the procedure also at any earlier prescribed small-gap threshold if needed, using a sufficiently small fixed positive exponent throughout. There are at most four truncated steps per stage. Every test removes at most one cell meeting the current tip, apart from swallowed regions. The inner diamond one layer smaller remains intact, and at least one other tip stays at distance $O(u)$ during a stage of target $u$ after the first. In the first stage use the initial conformal radius as upper bound. Thus $S\asymp u$ throughout. On entry after the preceding stage there are the same four arm witnesses from opposite tips as in (L3). Intervening updates at the other ends do not destroy these paths. Reflection as in [step §2](step.md) applies at the two extra tips. This proves (L3)–(L4) with these changes, by the very same summation.

Denote conditioning on pivotality of $e$ by $P_i^*$, and write $E_i$ for unconditioned expectation in the $i$th quad. Define $Q=G/H$. Until the procedure ends the probability of pivotality given a history is exactly $H$ of its current polygon. In particular for a terminal record $D'$ with a successful completion of the stages, and any nonnegative measurable test $f$ of the exploration history,
$$
       E_i^*[f(D')\mathbf1_{\rm complete}]
              =\frac{E_i[f(D')H(D')\mathbf1_{\rm complete}]}{H(D_i)}.
                                                                  \tag{Q4}
$$
All successive sharp angular thresholds can be decreased to ensure (Q1) applies on completion. At small-gap stops we need no division by the terminal $H$.

Let $\mathcal E$ mean completion without a small-gap stop. Then for some $c>0$,
$$
     P_i^*(\mathcal E^c)\le C s^{-c},\qquad
     Q(D_i)= E_i^*[\mathbf1_{\mathcal E}Q(D')]+O(s^{-c}).          \tag{Q5}
$$
Indeed the unconditioned contributions at the other stops to both $H$ and $G$ are at most $C\pi(R_i)t^{-c'}$ by (C1), angular decay of $g$ and (L3). The cumulative drift of $G$ is at most that order as well by (L4). Divide by the initial $H$ and use (Q4). For *any* sufficiently small $\sigma>0$ the additional exclusion of completed records with $\Delta(D')<s^{-\sigma}$ costs at most $C s^{-c(\sigma)}$ both in probability and in the expectation in (Q5), directly by (C1), the bound on $g$ and the last stage entry estimate. This additional threshold need not be the same as the one during the exploration.

## 2. Coupling and the cost of a path in the remaining region

Couple the two samples under $P_i^*$ to agree on the disk of radius $s^{3/4}$, except with probability $O(s^{-c})$. This is precisely the coupling of [ratio §§2–3](ratio.md), using the fixed pivotal test in place of $A(t)$ throughout and stopping the trials at sizes above $2s^{3/4}$. For clarity, in a trial at size $u$ the upper bound is $Ca\pi(u)$ and the common lower sublaw has mass at least $ca\pi(u)$ by the fixed-seed argument there, where $a$ in this sentence is the pretrial probability of reaching $10u$. Both types are joint wiring, and on a common successful flower we take identical inner completions given the same edge test. Failure leaves only exterior information for the next trial. There are a positive multiple of $\log s$ trials. This construction couples complete configurations. The tip explorations can then be read as functions of their respective samples.

By [the trace comparison](traces.md), outside an event of $P^*$-probability at most $Cs^{-c}$, if both procedures complete then their terminal polygons agree, including the boundary labels, inside radius $a=s^{2/5}$ up to fixed shrinkage. Ignore the simultaneous exchange of names of opposite sides. Here and below $P^*$ denotes the coupled law.

There is a second estimate for the fresh probabilities $B(D')$ of [the two bad annuli](local.md) in a terminal polygon. For some $c>0$,
$$
                    E_i^*[\mathbf1_\mathcal E B(D')]\le C s^{-c}.
                                                                  \tag{Q6}
$$
The point is that the four exposed arms are still present. On completing the stages, a fresh sample in the retained component is the true unconditioned continuation given the tests. In either bad annulus, of radii $x,y$, an open path of interior sites is disjoint from the two exposed primal witnesses, since all their interior sites were removed. The dual witness edges cannot be crossed. Likewise a fresh dual path avoiding free-side vertices is disjoint from the exposed dual witnesses by [the boundary observation](traces.md), and cannot cross a tested open bond. Thus either event supplies a **fifth arm** between the four alternating ones. Use a fixed factor of clearance at each end. The five-arm sequence is $10101$ up to cyclic shift or interchange of colors. All four original witnesses traverse both these annuli since they run to within $O(t)$ and $K$ in (Q2) is taken large enough.

By [DMT (2.4), Propositions 6.3 and 6.6](https://arxiv.org/pdf/2007.14707#page=26) the unconditioned probability of completion with this extra crossing in the fresh sample is bounded by
$$
          C\,\pi(t,x)(x/y)^2\pi(y,R_i)
             \ \le\ C\,\frac{\pi(R_i)}{\pi(t)}(x/y)^{2-\alpha}.
$$
Indeed multiply the three buffered annular bounds, ignoring fixed factors and treating a bounded ratio as cost one. This calculation uses the original unconditioned configuration before the exploration, by summing the conditional continuation probabilities. Multiply by $\sup_{\mathcal E}H(D')/H(D_i)\le C\pi(t)/\pi(R_i)$ in (Q4). Each $y/x$ grows as a positive power of $s$ and $2-\alpha=13/24>0$, proving (Q6). It is important here that $B(D')$ was a fresh probability and that the four exposed witnesses were actual paths.

## 3. Comparing the quotients

For agreeing polygons, Brownian motion from $o$ can have different exit data only after reaching radius $a$ before exiting. Since both radii are comparable to $t$, this costs $O((t/a)^{1/2})$ by Beurling. Thus harmonic measures of the four arcs agree up to that error, and the same holds for the marked images up to rotation. The logarithms of conformal radii differ by at most $C(t/a)^{1/3}$ as well. Indeed $\log S$ is the harmonic extension at $o$ of $\log|z-o|$ from the boundary. Truncate this function at $\log a$ and use the same exit coupling. On trajectories reaching radius $a$ the possible downward deviation of the truncated function is at most $C+\log(a/t)$. This costs at most $C(t/a)^{1/2}(1+\log(a/t))$, which is enough here. The excess above $\log a$ is bounded in expectation by integrating the Beurling tail. In what follows any fixed smaller power suffices.

On records with $\Delta(D')\ge s^{-\sigma}$, we have
$$
    c\pi(t)s^{-C\sigma}\le H(D')\le C\pi(t),
       \qquad 0<G(D')\le C\pi(t)
$$
by (Q1) and boundedness. For agreeing records satisfying that threshold in both domains, the derivative bound on $g$ in [step §1](step.md) therefore yields, with $c_1>0$ independent of sufficiently small $\sigma$,
$$
     |Q(D_1')-Q(D_2')|
       \le C s^{C\sigma}\big(s^{-c_1}+B(D_1')+B(D_2')\big),
$$
using (Q2). On exceptional couplings or failed stage completions the truncated quotient is at most $Cs^{C\sigma}$. Choose $\sigma$ small relative to the powers in (Q5) before the extra exclusion, (Q6), and the coupling error. The angular exclusion itself requires a little care since the two threshold tests can disagree. On successful couplings either both marks pass the test or, if one fails, **both** terminal gaps are at most $2s^{-\sigma}$ by harmonic measure comparison. Their total expected quotient contribution there is $O(s^{-c(\sigma)})$ by the last part of §1 applied with this doubled cutoff. On failed couplings discard each small-gap contribution separately before using the truncated bound. We conclude that
$$
                     |Q(D_1)-Q(D_2)|\le C s^{-c}.
$$
Taking $D_2$ a regular reference square and sending $R_2$ to infinity identifies the limiting quotient as $1/v_\infty$ by [limit §2](limit.md). This proves (Q3) at fixed separation.

To remove that restriction, take $s=R_1$ and still use an arbitrarily large regular reference for $D_2$. The only losses from the initial separation are the reciprocal of the initial $H(D_1)/\pi(R_1)$ in (Q4)–(Q6) and in estimates of exceptional events under pivotal conditioning. The common flower trials are uniform over all extendible exterior histories. By (Q1) the losses are at most polynomial in the reciprocal separation. All arm estimates take place inside the Koebe disk, and the stage error estimates are unchanged provided $\Delta(D_1)>R_1^{-\theta}$. Consequently one can choose a fixed positive $\delta$ sufficiently small after the preceding exponents and obtain a positive power for $\Delta(D_1)\ge R_1^{-\delta}$. For smaller separations apply (C1) and the decay of $g$ directly to the **absolute** difference in (Q3).

## 4. Fixed inner marks and both wirings

The same result covers alternating connections from the four marked sides to a fixed admissible inner square. Indeed apply (R1) in [the extension argument](ratio.md) at a **fixed** radius enclosing the inner test and the central edge. The two conditional extensions are within a power error of their strictly positive limits, since the four outer sides are at distance at least $R/4$. Dividing them cancels the shared macroscopic test. Thus for each fixed seed $J$ the outer probability is
$$
     c_J v_\infty G(D)+O_J(R^{-\alpha-\eta'})
$$
for some $c_J>0$, $\eta'>0$, with a possible reduction of the exponent. The same derivation works for the opposite type after duality with the exchanged marked sides, using the dual polygon convention, or by changing the boundary weight. In the latter method pivotality is split according to the central bond, which under joint wiring on this event has probability $p_c$ of being open. This follows by conditioning on the other bonds, since the two ends are already identified through the joint wiring. Changing to separate wiring multiplies the weight by two on geometric nonconnection and by one on connection. The normalizer is $1+C$ in the notation of [primitive §1](primitive.md). Thus the separate-wiring pivotal probability is the joint one times $(2-p_c)/(1+C)$. The power estimate for $C$ in (P1) suffices for separated marks and extends to the absolute error with arbitrary separation by the same small-gap split. Use (R1) within that type for its own seed constant.

These are results for actual connections to four **prescribed** sides in a finite domain. They do not impose an identification in the connectivity test itself. They also do not replace the full-plane unmarked event in the main theorem.
