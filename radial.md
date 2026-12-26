# Coupling the angles in radial time

This is a finite-scale comparison for two **lattice** processes. Its application to the four visits is in [the target argument](targets.md). The reference mesh can be arbitrarily fine. In particular we need no rate in a qualitative interface-convergence theorem. We couple Brownian paths with **frozen drift**, restarting at block boundaries. The cancellation in (V5) below is needed because the number of blocks diverges.

## 1. Radial coordinates

Use the four-marked observable with the joint wiring convention. The chart is a disk centered at the protected interior point, normalized to have positive derivative there in a fixed local coordinate. Write $\theta_j$ for the angles of the marks. During a phase grow only mark $i$, and keep continuous lifts, with the other three angles in cyclic order in $(\theta_i,\theta_i+2\pi)$. Write $\Delta$ for the smallest chordal gap. Time is the decrease in log conformal radius. In the exterior case, with expansion $A/z+\cdots$ at infinity, this is the increase in $\log A$. Put $\kappa=16/3$ and
$$
   b_i(\theta)=\kappa\partial_{\theta_i}\log Z_\circ(\theta),
   \qquad
   p_{ij}(\theta)=\cot((\theta_j-\theta_i)/2),\quad j\ne i ,
$$
where $Z_\circ$ uses absolute chordal distances in [Izyurov (1.1)](https://arxiv.org/pdf/2003.08735#page=3), with the original free intervals. These functions and their derivatives of any fixed order used below are bounded by $C\Delta^{-C}$ by that formula. Use the same labels under reflection, interchanging the direction of increasing angle.

Let $N$ be the large comparison parameter. Take the short steps in [step §§2–3](step.md) of size $h=N^{-b}$ for a sufficiently small fixed $b>0$. We require the scale controlling the mesh errors there to be at least $N^{1/2}$ at every use. We work up to an angular cutoff $d=N^{-\nu}$, taking $\nu>0$ sufficiently small after $b$. Throughout, $P$ denotes an upper bound $C d^{-C}$ with fixed finite exponents allowed to increase. By decreasing $\nu$ all finitely many polynomial losses can be made smaller than any prescribed fixed negative power of $\ell=h^{1/100}$. We also require the power errors in the one-step estimate before these losses to be $O(h^4)$, by the choice of $b$.

Write $\tau$ for a step's radial time and $X$ for the increment of $\theta_i$. With conditional expectations given the past, uniformly for $\Delta\ge d/2$, a full short step satisfies
$$
 \begin{gathered}
  |X|\le Ch,\qquad 0\le\tau\le Ch^2,\qquad E\tau\ge c h^2,\\
  EX=b_i E\tau+O(P h^3),\quad
  EX^2=\kappa E\tau+O(P h^3),\\
  \theta'_j-\theta_j=p_{ij}\tau+O(P h^3),\quad j\ne i.       \tag{V1}
 \end{gathered}
$$
In the disk of the current state the added hull lies within $Ch$ of the active point. The normalized map taking the remaining component to the disk has expansion
$$
      z\ \mapsto\ z+\tau\,V(z,\theta_i)+O(Cw^{-C}h^3),
   \qquad V(z,\theta)= z\,\frac{e^{i\theta}+z}{e^{i\theta}-z},
     \qquad |z|\le1-w,\quad w\gg h .                           \tag{V2}
$$
Here and in using the expansion we take $w$ a sufficiently small power of $N^{-1}$.

Indeed use the half-plane chart with initial active point $0$, center at $\mathrm i$ and angle measured from the active point by $2\arctan x$. In half-plane time $t$ the image of the center is $\mathrm i(1-2t)+O(h^3)$ and the derivative is $1+2t+O(h^3)$. Restoring the normalization gives $\tau=4t+O(h^3)$, active displacement twice the half-plane displacement up to $O(h^3)$, and passive displacement $4t/x_j+O(P h^3)$. Substitution in the Cayley map gives (V2). The active logarithmic derivative of the partition function on the line is twice the angular one at this point, since each distance transforms by one factor per endpoint and the derivative of the local metric factor vanishes at zero. Thus (S1)–(S4) give (V1), including the time lower bound by the second moment and the stopping rule. In the exterior use the same local estimates with protected probes in an open disk of the fixed probe annulus, where the three polynomial coefficients in (S4) are still controlled.

There is no loss from a passive mark near the chart pole. The expansion at passive points can be read in $1/x_j$ near infinity, by the same Herglotz expansion. For the analytic comparison (S3)–(S4) use the polynomial in disk coordinates, with denominator $\prod(z-e^{i\theta_j})^{1/2}$, numerator of degree at most one by covariance, and squared residue of modulus one at the source. Its derivatives cost only powers of $d^{-1}$ by first working in a chart with pole in a gap. Singular orders for the two active derivatives are unchanged since the active angle has nonzero derivative with respect to the line coordinate. The candidate identity at the pole follows by continuity. This proves the claimed uniformity.

## 2. One block

A block starts at gap at least $2d$ and consists of full short steps until accumulated radial time reaches $\ell$, so the overshoot is $O(h^2)$. Interrupt on a gap below $d$, on a failure of a required scale bound, or after $M=\lceil h^{-2-1/8}\rceil$ steps. The mesh bound is ensured separately at the application. We estimate the chance of any other interruption. Use the current angles at the beginning of each step. For step $k$ write $X_k=\mu_k+Y_k$, with $\mu_k$ its conditional mean. Then
$$
 E_{k-1}Y_k^2=\kappa E_{k-1}\tau_k+O(P h^3),\qquad |Y_k|\le Ch .
$$

Couple the block to a standard Brownian motion $W$ by embedding the centered increments $Y_k/\sqrt\kappa$. For clarity, a centered law in $[-C h,C h]$ is a mixture of centered laws on $\{-a,b\}$ with $0<a,b\le Ch$ and a possible mass at zero. If $\mu_-,\mu_+$ are the measures of negative and positive magnitudes, take mixing measure $(a+b)\mu_-(da)\mu_+(db)/m$, with $m$ the common positive and negative first moment, and treat $m=0$ separately. For each draw use the first Brownian exit from $(-a,b)$, then sample the rest of the step with its conditional law given the increment. The strong Markov property permits iteration. The Brownian time $\sigma_k$ has conditional mean $E_{k-1}Y_k^2/\kappa$ by optional stopping, and conditional second moment at most $Ch^4$ by comparison to exit from $(-Ch,Ch)$. These statements use the filtration before the fresh draw. Complete the Brownian path independently after the construction as necessary.

Put $u_j=\sum_{k\le j}\tau_k$. Uniformly for every prefix through the end or interruption of this block, except on probability $O(h^{1/2})$,
$$
 \left|\sum_{k\le j}\sigma_k-u_j\right|\le h^{1/2},\qquad
 \left|\sum_{k\le j}(\mu_k-b_i(\theta_{k-1})\tau_k)\right|
                \le P h^{1/2}.                                   \tag{V3}
$$
Indeed the drift errors sum to $O(P M h^3)$ and the maximal centered sums obey the $L^2$ martingale inequality with squared bound $P M h^4$. The same estimate for $\sum(\tau_k-E_{k-1}\tau_k)$ and (V1) exclude reaching $M$ before the other stops. By Gaussian tails and the reflection principle we may further impose
$$
 \sup_{0\le u\le 2\ell}|W(u)|\le \ell^{2/5},\qquad
 \sup_{\substack{0\le u,v\le 1\\ |u-v|\le 2h^{1/2}}}
       |W(u)-W(v)|\le h^{1/8}
$$
with failure smaller than any power of $h$, using overlapping intervals for the second bound. The angles change by at most $C\ell^{2/5}+P\ell$ over the block, by (V1), (V3) and the embedding. Thus the gap interruption cannot occur on these estimates.

For every prefix the active displacement is
$$
    \sqrt\kappa W(u_j)+\sum_{k\le j} b_i(\theta_{k-1})\tau_k
                         +O(P h^{1/8}).                           \tag{V4}
$$
The passive displacements are $O(P\ell)$, with total error in their Euler updates $O(P M h^3)$. Write $b_0=b_i(\theta_0)$ and $b'_0=\partial_i b_i(\theta_0)$ at the start of the block. The final displacement satisfies
$$
   \theta_{i,\rm end}-\theta_{i,0}
     =\sqrt\kappa W(\ell)+b_0\ell+
       \sqrt\kappa b'_0\int_0^\ell W(u)\,du+O(P\ell^{9/5}).          \tag{V5}
$$
In fact in the drift sum the passive increments cost $O(P\ell^2)$ and the square of the active increment costs $O(P\ell^{9/5})$. The linear increment can be replaced by $\sqrt\kappa W(u)$ at the left endpoint by (V4) and then throughout each time interval by the Brownian modulus. The overshoot costs at most $O(P h^{1/8})$. These estimates also handle zero-time steps. At intermediate times the active displacement differs from $\sqrt\kappa W(u)+b_0u$ by at most $P\ell^{7/5}$, taking the left endpoint angle on each step.

## 3. Two blocks at once

Given both pasts, couple the two Brownian paths on $[0,\ell]$ so that the functions $\sqrt\kappa W(u)+b_0u$ agree except with probability
$$
                   C|b_{0,1}-b_{0,2}|\sqrt\ell .
$$
Use maximal coupling of the shifted Gaussian endpoints and an identical Brownian bridge given the endpoints. Sample the discrete blocks by the conditional laws from §2, including any needed extra Brownian time. Only the **marginal** estimates of §2 and the centered Brownian marginals given the block pasts are used. In particular a decision to change tip or finish the exploration is made between whole blocks. Both unconditioned lattice marginals are preserved under such joint decisions by the domain Markov property. One can complete either sample conditionally at termination.

Use at most four successive phases, with at most $C(1+\log N)/\ell$ blocks in total. Assume the initial angles agree to $h$, after taking consistent lifts. Up to the joint stopping rule below, except with probability at most $P\ell^{1/4}(1+\log N)^C$, the angles agree to $P\ell^{3/4}$, allowing another power of $1+\log N$ in this bound. This holds throughout the blocks when matching fractions of their elapsed radial times, rescaling each duration linearly to length $\ell$ and allowing any intermediate angles at repeated times.

To prove this, the integral terms of (V5) in each sample are martingale differences at block times with conditional variance at most $P\ell^3$. Stop if a new block is not requested. Do not select only the successful couplings when computing this martingale. The maximal partial sums are bounded by $\ell^{3/4}$ except on probability at most $P(1+\log N)\ell^{1/2}$. The absolute remainder in (V5) sums to $P(1+\log N)\ell^{4/5}$. Thus through successful blocks in any one phase the active angle difference is bounded by the initial difference plus $O(P(1+\log N)\ell^{3/4})$, including intermediate times by (V4) and the Brownian modulus.

The passive differences stay bounded by the maximum of their initial difference and the maximal active difference, up to $O(P(1+\log N)h^{1/2})$. Here are details accounting for the differing time grids. Interpolate passive increments by integrating their piecewise constant velocities $p_{ij}$ on the rescaled block intervals. The total error, including changing the duration by $O(h^2)$ per block, is $O(P(1+\log N)(M h^3+h^2)/\ell)$. Over each step the interpolation moves by at most $P h^2$. Replacing the passive input to its velocity by the interpolated position therefore costs only $O(P(1+\log N)^2 h^{1/2})$ in integrated absolute error. Now $\cot((y-x)/2)$ is decreasing in $y-x$ on $(0,2\pi)$. Whenever the passive difference exceeds the maximum absolute active difference, its derivative cannot increase it except by the error. The reversed inequality handles a negative difference. The lifts stay in this interval relative to the active point, since all gaps are at least $d$ up to the stated errors. This proves the passive estimate with the harmless extra logarithm.

Induct over the four phases. To formalize the probability bound, stop also when a preceding block has failed a coupling or one of its error bounds, or when the preceding maximal sum test fails. On the surviving pasts the drift difference is at most $P(1+\log N)^C\ell^{3/4}$ by the angle estimates. Summing the Gaussian coupling errors and the marginal exceptional probabilities proves the assertion. This argument gives control up to any block stopping rule with the above gap, time and scale restrictions.
