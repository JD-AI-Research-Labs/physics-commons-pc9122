# Extension to any fixed number of free intervals

This supplement to [the four-point estimate](primitive.md) gives a power rate for all boundary sign partition ratios and all the corresponding FK martingale fields in a fixed alternating polygon. The proof reduces the identification of the coefficients to a **rank-one perturbation of a real diagonal matrix**. A diagonal sign inequality is essential in recovering the correct branch of a Cauchy matrix. Only the four-point result is needed in the arm argument.

## 1. Quantities and claim

Take $n\ge1$ disjoint free arcs on the simple dual polygon, alternating with $n$ jointly wired arcs, with the same conventions as in [primitive §1](primitive.md#1-statement). Denote the free arcs by $(p_i,q_i)$ in cyclic order. Write $R$ for the distance of the reference point to the boundary, $\lambda=\delta/R$ and $\epsilon$ for the minimum pairwise separation of the $2n$ images on the unit circle in the centered disc coordinate. Fix a smaller concentric disc of radius $r<1$. Write $P$ for constants of the form $C_{n,r}\epsilon^{-C_n}$, allowed to increase.

Let $E$ be an even subset of $\{1,\ldots,n\}$. In the spin expansion change the prescribed sign across exactly the free arcs in $E$. Denote the resulting partition function divided by that for all signs equal by $C_E$. The sign on one wired arc can be chosen arbitrarily to begin with. The same numbers are the probabilities, under joint wiring, of **no internal connection between wired arcs of opposite specified colors**. In the bond expansion this is precisely the compatibility condition for switching to those prescribed spins. Write $K$ for the skew-symmetric matrix with
$$
                      K_{ij}=C_{\{i,j\}}\qquad(i<j).
$$
For each $i$ let $\mathcal F_i$ be the observable of [Izyurov, Definition 3.1](https://arxiv.org/pdf/2003.08735#page=8) for the start at $p_i$ in the normalization of primitive §1.

Use a half-plane chart sending the reference point to $i=\sqrt{-1}$, with pole at the midpoint of the gap from $q_n$ to $p_1$ in the disc. Use the same letters for the real images
$$
                    p_1<q_1<\cdots<p_n<q_n .
$$
Thus their magnitudes and inverse separations are bounded by $P$. Put
$$
 \begin{aligned}
   P_0(z)&=\prod_j(z-p_j),& Q_0(z)&=\prod_j(z-q_j),\\
   a_i&=\sqrt{P_0(q_i)/Q_0'(q_i)},&
   b_j&=\sqrt{-Q_0(p_j)/P_0'(p_j)},\\
   B_{ij}&=\frac{a_i b_j}{q_i-p_j},&
   K_*&=2(I+B)^{-1}-I .
 \end{aligned}                                                    \tag{M1}
$$
The square roots here are positive. Denote the Pfaffian of a principal submatrix on $E$ by $\operatorname{Pf}_E$ with empty value one. Then for some $c>0$,
$$
  |C_E-\operatorname{Pf}_E(K_*)|\le P\lambda^c,\qquad
  \min_{\sigma=\pm1}\sup_{|\phi(z)|\le r}\sqrt R\,
        |\mathcal F_i(z)-\sigma f_i(z)|\le P\lambda^c             \tag{M2}
$$
for each $i$, where $\phi$ is the centered **disc** map. The sign is common on that disc for the given field. The functions $f_i$ are those of Izyurov (3.1)–(3.3) with the corresponding cyclic starting point. An explicit formula is given in §5. Constants are uniform over all polygon shapes, for sufficiently small $\lambda$ depending on $r$.

## 2. Boundary signs and an inequality

On the dual skeleton put zero-field Ising spins with coupling $\beta_c$ on nonfree edges and coupling tending to infinity along each free interval. Denote the common limiting spin on interval $j$ by $\tau_j$. Then
$$
                    C_E=E\!\left[\prod_{j\in E}\tau_j\right]
                       =\operatorname{Pf}_E(K).                  \tag{M3}
$$
Indeed, the high-temperature expansion on this graph has weights $\tanh\beta_c=\sqrt2-1$ on nonfree edges and one in the limit on free edges. The numerator has defects at one vertex of each selected free arc. It is the low-temperature expansion on the original faces, since each specified change of wired sign inserts one defect on that free arc. Toggling along the arc places the defect anywhere on it with no change of weight. The denominator is the even sum. The second equality is the planar boundary Pfaffian identity of Groeneveld, Boel and Kasteleyn, as in [Aizenman et al., Theorem 1.1](https://arxiv.org/pdf/1801.04960#page=3), first at finite couplings and then in the limit. The sites are in the indicated cyclic order on one face.

Introduce the orthogonal matrix
$$
           O=(I+K)^{-1}(K-I)=I-2(I+K)^{-1}.
$$
Skew symmetry gives $\|(I+K)^{-1}\|\le1$. We will use the exact sign
$$
                               O_{ii}\le0 .                        \tag{M4}
$$
To prove it take an independent copy $\tau'$ and expand
$$
 \det(I+K)
    =\sum_{E\text{ even}}\operatorname{Pf}_E(K)^2
    =E\prod_j(1+\tau_j\tau'_j)
    =2^n\Pr(\tau=\tau').
$$
Odd moments vanish. Its $i$-th diagonal cofactor is the same expression with coordinate $i$ omitted, hence at least half the determinant. This proves (M4).

## 3. A single interior evaluation

For the starting points $p_i$ choose signs as in the counterclockwise lift of [primitive §2](primitive.md#2-two-starts-on-the-same-polygon). The lifted exterior amplitudes at $q_j$ and $p_j$ form respectively the columns of $I+K$ and $K-I$. At the source interval the right-end amplitude is $1$ and the left-end amplitude is $-1$. At every other interval $j$ the pair of defects gives $C_{\{i,j\}}$ and the lift from $p_i$ gives the sign of $j-i$. The same extra-leaf convention applies to each source separately.

Take the primitives of each field and of each pairwise sum as in primitive §§2–3. Subtract the individual primitives and divide by two to form the mixed entries, using the individual primitives on the diagonal. During counterclockwise traversal add the outer product of the corresponding lifted column at $p_j$ and subtract the outer product of the other column at $q_j$. The total jump vanishes since
$$
       (I+K)(I+K)^t=(K-I)(K-I)^t.
$$
The levels after any common choice of initial zero are bounded by a constant depending on $n$. The local sub- and superharmonicity calculations apply to each square primitive including the pairwise sums. The exit proof of [primitive §4](primitive.md#4-a-quantitative-harmonic-measure-comparison-on-a-rough-polygon) now has $2n$ exceptional arcs. Thus the derivative estimate (P10) applies to each entry.

Write $D_p,D_q$ for the diagonal matrices with the indicated entries. In the half-plane the derivatives of the harmonic extensions, with factor $2\pi i\partial_z$, form the symmetric matrix
$$
 \begin{aligned}
 M(z)={}&(I+K)(zI-D_q)^{-1}(I+K)^t\\
        &\quad -(K-I)(zI-D_p)^{-1}(K-I)^t .                       \tag{M5}
 \end{aligned}
$$
Indeed a jump of size $j$ at a real point $x$ contributes $-j/(z-x)$. By (P10) after scaling and mapping, $M(i)$ is within $P\lambda^c$ in norm of a complex symmetric matrix of rank at most one. For clarity, use the same nearest lattice edge at the reference point for all fields. Their pair products form one outer product, with a common derivative factor for changing chart. All estimates are in a fixed interior neighborhood and the error from rounding to the nearest edge is included there.

Multiply left and right by $(I+K)^{-1}$ and its transpose, then left by $iI-D_q$ and right by $iI-OD_pO^t$. These operations send $M(i)$ to
$$
                              D_q-O D_p O^t .
$$
Consequently this **real symmetric** matrix has second singular value at most $P\lambda^c$ if $n\ge2$. Its trace $\sum_j(q_j-p_j)$ is positive and bounded below by an inverse polynomial in $\epsilon^{-1}$. Hence
$$
                    D_q-O D_p O^t = v v^t+O(P\lambda^c)            \tag{M6}
$$
for a real vector $v$, taking the positive leading eigenvalue and its unit eigenvector. The notation $O(\cdot)$ on an error is the ordinary norm bound. Here and below we may assume $\lambda^c$ smaller than any required fixed inverse polynomial in $\epsilon^{-1}$ by enlarging the loss in (M2). Uniform bounds for the exact comparison quantities in the complementary range also follow below.

## 4. Recovering the branch

Put $w=O^t v$. Evaluate the characteristic polynomial of $O D_p O^t$ using (M6) at $q_i$. For the diagonal matrix minus $v v^t$ the rank-one determinant formula gives $v_i^2 Q_0'(q_i)$ at that point. All entries are polynomially bounded, and $|Q_0'(q_i)|$ is bounded below by an inverse polynomial, so
$$
          v_i^2=a_i^2+O(P\lambda^c).
$$
Similarly $O^t D_q O=D_p+w w^t+O(P\lambda^c)$ gives $w_j^2=b_j^2+O(P\lambda^c)$ by evaluating at $p_j$. All $a_i,b_j$ and their reciprocals are polynomially bounded. Multiplying (M6) by $O$ on the right gives
$$
                  (q_i-p_j)O_{ij}=v_i w_j+O(P\lambda^c).
$$
Under the small-error assumption, (M4) forces $w_i$ and $v_i$ to have opposite signs for every $i$. With $J=\operatorname{diag}(\operatorname{sgn}v_i)$ this proves
$$
                           O=-J B J+O(P\lambda^c).                \tag{M7}
$$

We record exact algebra about $B$. The partial fractions
$$
       \frac{P_0(z)}{Q_0(z)}=1+\sum_i\frac{a_i^2}{z-q_i},\qquad
       \frac{Q_0(z)}{P_0(z)}=1-\sum_j\frac{b_j^2}{z-p_j}
$$
show by evaluating divided differences and derivatives at the $p_j$ that $B^t B=I$. They also give $B b=a$ and $D_q-BD_pB^t=a a^t$, where $a,b$ here are the column vectors of the positive numbers in (M1).

The principal minors of $B$ are positive by the Cauchy determinant. Indeed with $k$ indices the numerator sign of the Cauchy determinant on increasing rows and columns is $(-1)^{k(k-1)/2}$ and this is also the denominator sign by interlacing. Thus $\det(I+B)\ge1$. For $i<j$ the entry $(I+B)^{-1}_{ij}$ is strictly positive. To see the sign, expand its cofactor by selecting identity entries. For each subset $A$ of the other indices one gets minus the minor of $B$ with rows $(A,i)$ and columns $(A,j)$, appending $i,j$ **after** the same list $A$ in increasing order. This follows also by differentiating the principal-minor expansion in entry $(j,i)$. The mixed minor is negative. In the Cauchy determinant the row and column factors involving $A$ alone have positive combined sign. The extra numerator sign is
$$
              (-1)^{|A|+\#\{l\in A:l>i\}+\#\{l\in A:l>j\}},
$$
whereas the extra denominator sign is
$$
              (-1)^{1+\#\{l\in A:l>i\}+\#\{l\in A:l<j\}} .
$$
They differ. This proves positivity and gives a polynomial lower bound from the term $A=\varnothing$, since $\det(I+B)\le2^n$. Orthogonality implies $K_*$ is skew, and the determinant bound controls $\|(I+B)^{-1}\|$ by a constant depending on $n$.

Taking the inverse transform in (M7) is stable, since $(I-O)^{-1}=(I+K)/2$ is bounded as well. Hence $K=J K_* J+O(P\lambda^c)$. The actual $K$ has nonnegative entries above the diagonal, while $K_*$ has strictly positive ones there. Taking absolute values proves
$$
                           K=K_*+O(P\lambda^c)
$$
even without using the lower bound. Equations (M3) and (M1) now give the partition estimates of (M2).

## 5. The fields

Replace $K$ by $K_*$ in (M5). With $d_j(z)=a_j/(z-q_j)$, the resulting matrix is
$$
             M_*(z)=\frac{Q_0(z)}{P_0(z)}
                 (I+K_*)d(z)d(z)^t(I+K_*)^t .
$$
Indeed $D_q-BD_pB^t=a a^t$, so the resolvent difference is the rank-one inverse update with denominator $1+\sum_j a_j^2/(z-q_j)=P_0(z)/Q_0(z)$. In particular the $i$-th field in the half-plane is, up to sign,
$$
          f_i(z)=\frac{N_i(z)}{\sqrt{P_0(z) Q_0(z)}},
       \qquad
          N_i(z)=Q_0(z)\big[(I+K_*)d(z)\big]_i .                  \tag{M8}
$$
The polynomial $N_i$ has degree at most $n-1$. We have
$$
 \begin{aligned}
       N_i(q_j)&=Q_0'(q_j)a_j(I+K_*)_{ij},\\
       N_i(p_j)&=Q_0(p_j)(K_*-I)_{ij}/b_j,
 \end{aligned}
$$
the second by $d(p_j)=-B_{\cdot j}/b_j$. For $j\ne i$ these signs are opposite, by interlacing and strict positivity above the diagonal. Thus $N_i$ has one zero in each of the $n-1$ other free intervals and no other zero. The residues of $f_i^2$ are the negative and positive column squares at $p_j$ and $q_j$, respectively, by (M5). In particular at $p_i$ the residue is $-1$. The zero and residue data give precisely [Izyurov (3.2)–(3.3)](https://arxiv.org/pdf/2003.08735#page=9) by removing the square roots of the two ends of each free interval. For a different cyclic start one can first move the pole to the wired gap before that start. Under the Möbius map a polynomial numerator of degree at most $n-1$ transforms with degree $n-1$ in homogeneous coordinates, so the boundary zero statement persists, and the residues of the squared differential are invariant.

In the centered disc coordinate the numerator of $f_i^2$ over $\prod_j(\zeta-\phi(p_j))(\zeta-\phi(q_j))$, with the physical marks understood, has its $2n-2$ roots on the circle, counted with multiplicity. Its leading constant in modulus is at least $2^{-(2n-2)}\epsilon^{2n-1}$ by evaluation at the source. Thus on each fixed smaller disc the field is bounded away from zero by an inverse polynomial. It is also bounded above by the diagonal harmonic derivative formula with bounded coefficients. Applying (P10) with the recovered matrix and then the uniform sign argument of [primitive §5](primitive.md#5-derivatives-and-the-rank-one-identity) proves the second assertion of (M2). All bounds discarded in the large-error case follow from the same exact estimates for $K_*$ and $f_i$, and from the bounded primitives for the lattice fields.
