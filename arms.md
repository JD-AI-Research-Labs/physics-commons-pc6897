# Four arms under independent deletion

Start with the infinite-volume critical square-lattice FK measure with $q=2$. Keep each open edge independently with probability $e^{-t w_e}$ for deterministic weights in $[0,1]$. At this point ignore spins. Throughout we use the *surviving* open edges and the duals of all the other edges. These laws are not assumed to be random-cluster laws. Write
$$
       \pi(r,R)=\mathbb P_0(A_4(r,R)),\quad
       \pi(R)=\pi(1,R),\qquad M_R=R^2\pi(R),
$$
where $A_4$ denotes four alternating arms in the square ring of radii $r,R$. Use lattice rounding, a fixed small starting radius instead of one if necessary, and probability one for empty or bounded-ratio factors in **estimates**. We use [the critical inputs (M1)](moments.md), in particular
$$
      M_s/M_R \le C(s/R)^\epsilon\qquad (1\le s\le R)                  \tag{1}
$$
for some $\epsilon>0$. We prove

* uniformly over weights, centers and $1\le r<R\le N$, for any fixed $K$,
$$
       \sup_{0\le t\le K/M_N}\mathbb P_t(A_4(r,R))\le C_K\pi(r,R),   \tag{2}
$$
* for **homogeneous** deletion ($w_e=1$), for a small constant $c_0$,
$$
       t M_R\le c_0\quad\Longrightarrow\quad
                  \mathbb P_t(A_4(1,R))\ge c\pi(R).                   \tag{3}
$$

The upper bound is also valid with arbitrary remote conditioning on the underlying FK and deletion variables, by the [buffer comparison](domination.md). Constants may depend on fixed buffer ratios. One may first trim either end by a constant factor.

## 1. Interior changes only

We use a small modification of an arm comparison. In testing arms, turn on deletion **only away from the two boundaries**. This avoids any derivative estimates on arms in a half-plane.

Here are the planar details. One can cut the square annulus along two nearby lattice contours of faces, stopping arms at their first or last intersection with each cut, with primal and dual ends alternating. Equivalently use disjoint primal paths and dual paths crossing the annulus between the two rims, stopping in the terminal layers. The arms are simple, with only their respective ends in the terminal layers. Use a constant number of extra lattice layers if needed to pass between the conventions. All inclusions below use a fixed multiplicative buffer. Two spanning primal paths separated on both sides by spanning dual paths are in different open components of the annulus, and conversely two different spanning components yield the separating dual paths, by planar duality in the sectors between them. The same holds with the colors exchanged. These statements use connectivity *inside* the annulus, with no identification along its boundary.

If an edge $e$ changes the test, in the configuration with four arms some arm runs through that edge or its dual. A square about its midpoint strictly inside the annulus then has four arms from the immediate vicinity of $e$ to its boundary. To see this, suppose closing an edge destroys the test. Follow the open crossing using it. In a disk contained in the annulus the two ends of the edge cannot be rejoined by an open detour after closure. Such a detour would keep the two spanning open components distinct and spanning. Equivalently, one could use the detour and the other spanning component, separated by the two original dual arms. The two open pieces reach the boundary of the disk, so the separating interface supplies two closed dual arms to that boundary, starting at the two incident faces. More explicitly take the boundary of the component of one endpoint in the disk after closing the edge. The dual segment through the edge separates the two endpoints, and it cannot close up inside the disk since each endpoint still connects to the rim. Removing the segment leaves the two arms. The reverse change uses duality. This argument also works with cut contours, since the detour is interior. The four local arms outside a fixed neighborhood do not use the state of $e$.

In addition, on both sides of the distance scale of $e$ from the ring center, the annuli away from it must have four arms about the original center. This follows by truncating the witness in the configuration having the four arms.

## 2. A comparison uniform in the profile

For fixed $N$ let $H(u)$ be the maximum of one and the supremum of the ratios of the arm probabilities to their critical values, for all translates, profiles, $r<R\le N$ and $0\le t\le u$. It is continuous in $u$ since only finitely many sizes and compact sets of finitely many weights are needed, up to translation. Short inner scales can be fixed at one small admissible size, enlarging the constants below.

Consider evolving from no deletion to a specified profile supported on the middle part $4r\le |e|\le R/4$, in maximum norm relative to the center. For $s\le u$ differentiate by the independent retention variables, first conditioning on the original FK sample. In absolute value each edge contributes at most the probability of being able to change the test by toggling the edge. For $d\le |e|<2d$, use the three necessary annular tests from §1:
$$
    (r,d/16),\qquad (32d,R),\qquad (1,d/16)\text{ around }e .
$$
Omit short or reversed tests. The nontrivial tests can be given disjoint fixed buffers, adjusting 16 and 32 upwards if needed. By the buffer comparison they cost together at most
$$
      C H(u)^3\,\pi(r,R)\pi(d).
$$
Indeed their critical probabilities multiply to at most this critical factor times a constant by quasi-multiplicativity. A remote condition on the true variables lets us multiply upper bounds even in the inhomogeneous model. All the tests avoid $e$. Thus summing over geometric distance scales and integrating gives
$$
  |\mathbb P_u(A_4(r,R))-\pi(r,R)|
       \le C u H(u)^3\pi(r,R)\sum_{d\le R\ {\rm dyadic}} M_d
       \le C' u H(u)^3\pi(r,R) M_R.                                \tag{4}
$$
The same estimate applies with any fixed buffers in the support restriction (edge distances bounded below by a fixed multiple greater than one of $r$ and above by a fixed fraction of $R$). One may include a fixed-size core when $r$ is fixed, paying $O(u H(u)\pi(R))$ by the outer arm test alone.

For a general profile use the comparison in reverse. Start with the general law having the four arms and restore the bonds in the middle part $4r\le |e|\le R/4$. The probability lost from the **original** arm test is bounded by the right side of (4), since throughout this interpolation all weights are still bounded by one. After restoration the test implies critical arms between $8r$ and $R/8$. Thus, including bounded-ratio rings,
$$
                 H(u)\le C_1+C_2 u M_N H(u)^3 .
$$
In this interpolation one can decrease the time on the middle bonds from $u$ to zero while holding the others fixed at time $u$. This explains the supremum over inhomogeneous laws. Continuity from $H(0)=1$ now implies $H(u)\le 2C_1$ up to $c_1/M_N$, by choosing $c_1$ small enough to prevent a first equality.

For (3) start with critical arms to $8R$ and thin inside radius $2R$, including the core. By (4) and the just proved uniform estimate with $N=8R$, the probability lost is at most half the starting probability for $tM_R$ sufficiently small, using $M_{8R}\le C M_R$. Surviving arms imply the desired test in the thinned law. For (2) at general fixed $K$, use (1) with a sufficiently small fixed $\lambda=\lambda(K)>0$. The estimate holds through radius $\lambda N$ and all $t\le K/M_N$. Trim larger tests to that radius, or use one if $r$ is already comparable to it. This costs a factor depending only on $K$ by (M1).
