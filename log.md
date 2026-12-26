# Research and review record

26 December 2026. The [catalogue entry](https://openrsi.foundation/openrsi-physics/commons/p/PC-009122/) is for expert review. We found no existing contribution to this item in the submission search.

## Motivation and approach

* [Pei's four-arm preprint](https://peabrane.github.io/files/papers/the-bulk-alternating-four-arm-exponent-of-critical-fk-ising.html) uses two interfaces and the continuum Green function for the exponent. See also [Pei on mixing and thermal exponents](https://arxiv.org/abs/2612.12312). Our target was the limit after multiplication by the exact power.
* [Du, Gao, Li and Zhuang](https://arxiv.org/abs/2205.15901) prove sharp results for triangular site percolation. The conditional law for the present problem retains a boundary partition. We used the FK flower and exposition estimates to keep this partition in the comparison. The exterior of a successful four-petal domain can produce two different types.
* An initial route asked for a rate in full multiple-curve convergence. Instead we separated qualitative identification of the angular profile from summable error in one local step. The short-step method needs a rate for a fermionic observable. This led to the mixed primitive calculation and, separately, its extension by the boundary Pfaffian.
* For iteration, following just one growing end does not immediately give the required four-arm cost. The final procedure alternates two opposite ends, stopping the short step early on reaching a target. We used the costs of these partial steps in the expected step count.

## Audit

The review covered the equations for both color assignments, rank-one identity, normalization of the edge observable, the one-sign estimate on a compact disk, the Cauchy matrix signs and the resolvent calculation. We checked the two outcomes of each bond test against the retained polygon, including a cut-off pocket, and tested the martingale argument against a change of source sign. The triangular system in the short-step comparison uses the nonzero singular coefficient, and remains invertible at polynomial cost even if a numerator zero approaches a mark.

On the geometric side we compared the arm tests, verified how the exterior information is restricted on failures, corrected the clearance of the flower annulus and distinguished the two exterior wirings. We checked the crowded-end estimates separately for a free and a wired short side. For the two-curve input we supplied the centered-coordinate argument to avoid assuming physical access to every exposed mark. For the macroscopic annulus we used the wired-domain loop convergence convention and generic cuts. A further review identified that set convergence alone would not exclude multiplicities. We added an explicit argument using the free bank inside a surrounding loop and repeated the checks of the arm comparisons and limiting steps.

The last checks were the four actual paths at stage entry, the finite sum of expected errors down to a fixed scale, the uniformity needed for the Cauchy criterion, and positivity of the constant after removing the outer marks. The final argument uses qualitative convergence in two places, which is why the result states a vanishing relative error without a power rate. All checks here concern mathematical arguments and cited hypotheses. They are internal reviews, not external refereeing.

## Quantitative marked-domain extension

A second argument compares the quotient of the continuum coefficient and the discrete pivotal probability under pivotal conditioning. We checked the angular lower bound by disjoint tubes, the monotone coupling stopped at the single common pin, and the extra arm in the original sample on averaging the bad event. A separate review of the medial prefixes added a condition on an entire neighborhood of each landing to keep all four labels accessible. Both new corner cases and the return to an unconditioned sample were checked again. The powers in the small-gap exclusions are chosen in sequence, with the initial separation exponent last. Finally we checked the fixed-seed division and the weight change for separate wiring. The completed review found no outstanding error. The power estimate is for prescribed sides only.
