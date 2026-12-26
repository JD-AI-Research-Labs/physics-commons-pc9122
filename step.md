# An approximate harmonic function for four marked ends

Use the alternating quadrilaterals of [Izyurov, §§2–3](https://arxiv.org/pdf/2003.08735#page=5), writing I for that paper. The two wired intervals are wired together for the weights. On the boundary of the domain $D$ write $b_1,\ldots,b_4$ for the four changes, with $(b_1,b_2)$ and $(b_3,b_4)$ free. Use a fixed interior point $o$ and let $S$ be the conformal radius there in lattice units. Let $\Delta$ be the least pairwise chordal distance on mapping to the disk with $o$ at its center. We use $P(\Delta)$ for a bound $C\Delta^{-C}$, whose constants can increase from one line to the next.

## 1. The continuum observable

Let $\alpha=35/24$, $\kappa=16/3$. Denote by $G(D)$ the coefficient of $\epsilon^\alpha$ in the probability that **both** curves of the limiting multiple SLE reach the Euclidean disk of radius $\epsilon$ about $o$. By [I Theorem 1.1 and §5](https://arxiv.org/pdf/2003.08735#page=3) and [Zhan, Theorem 1.1](https://arxiv.org/pdf/1806.09663#page=2) this is a mixture of two explicit Green functions, with mixing weights the continuum pairing probabilities. Set
$$
                  G(D)=S^{-\alpha} g(b_1,b_2,b_3,b_4)
$$
using the four images on the unit circle in $g$. Here are properties we use.

* $g$ is strictly positive on distinct points, is bounded, and satisfies $g\le C\Delta^\zeta$ for some $\zeta>0$. In each pure pairing Zhan's factors have positive exponents $8/\kappa-1$ on the two paired chord lengths, $4/\kappa$ on the two diagonals, and reciprocal hypergeometric function of the cross-ratio made with the remaining two sides in the numerator. In the case of collapse of an unpaired side with other gaps bounded below, the pure Green function need not vanish. But the probability of this pairing tends to zero with a power, as detailed below.
* All derivatives up to fixed order at separated marks are bounded by $P(\Delta)$. This follows directly from the same formulas. In the hypergeometric integral use $1-xu\ge 1-x$ for $0\le u\le1$ and the positive lower bound for the denominator. The two cross-ratios and their complements are bounded below by a power of $\Delta$.
* Explore from $b_1$ for a small time leaving all marks distinct and away from $o$. The Green function in the remaining marked domain is a local martingale. Indeed stop with positive margins from collisions and a neighborhood of $o$. The explored segment cannot itself visit a sufficiently small disk. Apply the multiple SLE domain Markov property to the conditional probability of the two visits, divide by $\epsilon^\alpha$ and use Zhan's uniform upper bound (1.3) to pass to the limit. One can further restrict to a small hull at the start, before any disconnection of the other points.

For detail on the pairing weights, the probability of geometric primal connection is $1-Z_{+-}/Z_{++}$ by coloring the two prescribed arcs. Indeed the plus-plus spin constraint relative to the opposite one only gains configurations having a connection. With all wired arcs of fixed plus spin the FK weights agree with joint wiring. In the no-connection case changing the second pinned color is weight preserving. By [Izyurov, Corollary 2.7 and the four-point formula of §4](https://arxiv.org/pdf/1404.0239) this gives the limiting probabilities. Alternatively the two partition functions in the notation of I (1.1), with $\chi>1$ and the same distance factors, give the ratio
$$
                   \left(\frac{\chi^{1/4}-\chi^{-1/4}}
                                    {\chi^{1/4}+\chi^{-1/4}}\right)^{1/2}
$$
for the choice with **small wired arcs giving a ratio near one**, i.e. $\chi$ is the product of the diagonals divided by the product of the two wired lengths. In particular as one side shrinks the probability of the pairing not pairing its two ends tends to zero with a power whenever the other three gaps are bounded below. Quantitatively, if either diagonal is below $\Delta^{1/4}$, Zhan's diagonal factor already gives power decay. Otherwise the product of the diagonals is at least $\Delta^{1/2}$, so the cross-ratio formed from the smallest side and the opposite side is $O(\Delta^{1/2})$. The corresponding unpaired weight has power decay by the formula. This proves the first assertion.

## 2. A short lattice step

Map the component of $o$ to the upper half-plane by $\phi$ sending $o$ to $i$, placing the pole in the middle of a largest complementary circle arc. Thus all $x_j=\phi(b_j)$ are bounded and their separations bounded below by $c\Delta$. Cyclic order on the compactified line is understood. Write $x=x_1$. Explore the discrete interface from $b_1$, using [I §2](https://arxiv.org/pdf/2003.08735#page=7), until in this chart either the hydrodynamic half-plane capacity reaches $2h^2$ or the driving point first moves by $h$. We use $S^{-c_*}\ll h\ll\Delta$ with $c_*>0$ sufficiently small. At the stop write $2t$ for the capacity and $X$ for the tip displacement after mapping out the hull.

We recall the elementary geometric estimates in this procedure. Use the elementary [polygon updates](peel.md) starting with the wired bond at the mark. On a closed update the tip moves on the real boundary with no growth of the hull. On an open update take the image of the removed cell together with the cut-off components. The map is always the exact uniformization of the retained dual polygon, so the resulting maps compose. With errors $O(S^{-c_*})$ in the chart, the following estimates hold:
$$
 \begin{gathered}
     t\le 2h^2,\qquad |X|\le2h,\qquad t+X^2\ge c h^2,\\
     x'_1=x+X,\qquad x'_j=x_j+\frac{2t}{x_j-x}+O(P(\Delta)h^3)\quad(j\ne1),\\
     L(z)= z+\frac{2t}{z-x}+O(h^3)
                           \quad (|z-i|\le1/2).                    \tag{S1}
 \end{gathered}
$$
Here $L$ is the map removing the hull and the last estimate also holds for the first derivative on a slightly smaller disk. The hull stays within $O(h)$ of $x$. Here and below the outer stopping rule can also stop the step earlier (without the lower bound on $t+X^2$). For details, each elementary step before stopping is in a half-disk of radius $\lambda=O(S^{-c})$ in the current chart about the current driving point, by [the polygon update](peel.md) and [the boundary estimate](primitive.md). The image of the new tip under its mapping-out function also stays within $O(\lambda)$ of the old one. The half-disk bound gives capacity at most $C\lambda^2$ and the real interval of the mapped hull has length $O(\lambda)$ by comparison with the half-disk (or the area theorem). These estimates apply successively by a first-exit argument, since the total capacity remains small and the image of $o$ remains close to $i$.

With capacity increment $2dt$, away from this half-disk the elementary map is $z+2dt/(z-x_{\rm current})+O(\lambda\,dt/|z-x_{\rm current}|^2)$. This follows from the Herglotz integral for the inverse map, with positive mass $2dt$ supported on the mapped interval, by inversion. Summing while the driving points stay within $h$ of $x$ gives (S1), using $\lambda\ll h^3$, with derivative control by Cauchy's formula. The total hull also stays within $O(h)$ of $x$, since outside a large enough multiple of $h$ the successive displacements sum to at most $C h^2/\operatorname{dist}(z,x)$, by the same expansion. No other marked point is separated at this step. The crossing between the two wired arcs is not yet decided by the exploration. A fixed edge at $o$ is still unexamined. The conditional probability of its pivotality is the pivotal probability in the new marked domain. Indeed in tracing an interface the free and wired banks extend the two adjacent arcs. A swallowed pocket with no other mark cannot change their geometric connection.

Reflection of the polygon and cyclic relabeling permit the step at any of the four marks. We will not change the growing mark during a step.

## 3. Analytic comparison

In the chosen chart the continuum martingale observable $f$ of [I (3.1)–(3.3)](https://arxiv.org/pdf/2003.08735#page=10) has the form
$$
                  f(z)=\frac{P_1(z)}{\prod_{j=1}^4(z-x_j)^{1/2}},
$$
where $P_1$ is linear or constant and the leading square-root singularity at $x$ has nonzero coefficient of fixed modulus. Continue branches locally from the starting data. This formula applies also if the pole is not in the last gap, by real Möbius covariance. All derivatives of fixed order in $x_j$ and in $z$ on the interior disk are bounded by $P(\Delta)$. Indeed one may first place the pole in the last gap, using a change of chart with coefficients and inverse separations bounded by powers of $\Delta^{-1}$ and then use the displayed linear conditions in I. The same estimates hold for the differentiated chart factors.

Let
$$
 \mathcal T f=\frac{2}{z-x}\partial_z f-\frac{1}{(z-x)^2}f
                           +\sum_{j\ne1}\frac{2}{x_j-x}\partial_{x_j}f,
 \qquad B=\kappa\partial_x\log Z
$$
with $Z$ from I (1.1) in this chart. By the continuum martingale identity in I §§4–5,
$$
            \mathcal T f+B f_x+\tfrac{\kappa}{2} f_{xx}=0 .         \tag{S2}
$$
The corresponding identity holds for $G$ with $o$ represented by $i$, transforming with its interior exponent instead of the spinor factor. This follows from §1 and Itô's formula. We need only the identities before collisions, with a choice of pole away from the driving point. The drift has bound $P(\Delta)$.

Use [the spinor comparison](primitive.md) in both the current and stopped domains on the inverse images of a disk about $i$ of fixed small radius. Transform by the same starting coordinate factor. By optional stopping of the **discrete** martingale [proved for these updates](peel.md) (cf. [I Lemma 3.3](https://arxiv.org/pdf/2003.08735#page=9)) and the covariance (3.1),
$$
       f(z)=E[\varepsilon L'(z)^{1/2}
                       f(L(z);x'_1,\dots,x'_4)]+O(P(\Delta) S^{-c}).   \tag{S3}
$$
Here $\varepsilon\in\{-1,1\}$ is one possible change of the global sign. Use lattice probes at the nearest edges and the interior derivative bound to pass to continuum coordinates. They lie in the same component throughout the step. The error is uniform and the sign is common on the disk. In particular no sign selection for the discrete observable across domains has been assumed.

Expand the right side using (S1) and (S2). For $D_0=h^3+S^{-c}$ this gives
$$
 (E\varepsilon-1)f+
        E[\varepsilon(X-Bt)]f_x+
       \tfrac12 E[\varepsilon(X^2-\kappa t)]f_{xx}
                                      = O(P(\Delta)D_0).           \tag{S4}
$$
The coefficients are each $O(P(\Delta)D_0)$. Indeed multiply by $\prod(z-x_j)^{1/2}(z-x)^2$. The three functions become polynomials of bounded degree with successive vanishing orders $2,1,0$ at $x$, their first nonzero coefficients being $P_1(x),P_1(x)/2,3P_1(x)/4$ respectively. The modulus of $P_1(x)$ is bounded below by $c\Delta^{3/2}$ by the normalization at $x$. Polynomial coefficients are controlled by the norm on the interior disk, so this is a triangular system with polynomial loss.

In particular $\Pr(\varepsilon=-1)=O(P(\Delta)D_0)$. Removing the signs in the other two estimates costs the same order. Taylor expansion for $G$ and its continuum identity now yield
$$
       |E G(D')-G(D)|\le C S^{-\alpha}P(\Delta)(h^3+S^{-c}).         \tag{S5}
$$
Also $(1+\kappa)E t\ge c h^2(1-p)-O(P(\Delta)D_0)$ by (S1) and the second moment comparison, where $p$ is the probability of an early stop by the outer rule. The decrease of $\log S$ is nonnegative and equal to $4t/(1+x^2)^2+O(h^3+S^{-c})$ by the derivative at $i$ of the half-plane map. Consequently there exist $b,\theta>0$ with the following property. Take $h=S^{-b}$ and stop taking steps if $\Delta\le S^{-\theta}$. Otherwise the absolute error per step is at most $C S^{-\alpha-2b-b/2}$ and the expected decrease in $\log S$ is at least $c S^{-2b}(1-p)-C S^{-2b-b/2}$. Take $b$ sufficiently small relative to all the mesh exponents first and then take $\theta$ sufficiently small relative to $b$.
