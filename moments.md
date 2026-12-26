# Pivotal moments and transfer of small failure probabilities

Work in the full plane at critical FK–Ising coupling. Denote by $\mathbb P_t$ the joint law of the spins and the bonds after independent retention with probabilities $e^{-t w_e}$, for deterministic $0\le w_e\le1$. The spin marginal is unchanged. Use squares $B(r)$ in the maximum norm, and let $A$ be the event of a radial open crossing from $B(N)$ to the outside of $B(4N)$. Let $\mathcal B$ be the edges with midpoints in $B(3N)\setminus B(2N)$. Bounded changes of these cuts in lattice units make no difference to the estimates. Assume $\operatorname{supp}w\subset\mathcal B$.

Write $\pi(r,R)$ for the ordinary critical alternating four-arm probability in the full plane, $\pi(R)=\pi(1,R)$ and $M_N=N^2\pi(N)$. For short distances use $\pi(1)=1$ and round radii to lattice scales. We use
$$
          \pi(r,R)\asymp\pi(R)/\pi(r),\qquad
          \pi(r,R)\ge c(r/R)^\alpha,\qquad 0<\alpha<2.               \tag{M1}
$$
These are [Duminil-Copin, Manolescu and Tassion, Propositions 6.3 and 6.8](https://arxiv.org/pdf/2007.14707#page=25). Constant factors in radii are harmless by (M1).

The further input is the **four-arm upper bound for deletion**. At $0\le t\le K/M_N$, an alternating arm test in a bulk annulus of radii $r,R$ with $R\le N$ costs at most $C_K\pi(r,R)$, also given the original FK bonds and retention variables outside the enlarged annulus of radii $r/2,2R$. Any fixed larger buffer factor works by changing the numerical radii below. This is the use of the separate arm estimate with remote boundary conditions. Only the original FK bonds and deletion variables are conditioned on in multiplying these costs. In particular we do **not** condition on the spins in the moment bound.

## 1. A joint pivotal estimate

Let $Y$ count all pivotal edges of $A$ in $\mathcal B$ in the retained configuration, whether open or closed. A pivotal edge has four alternating arms in the retained picture from a bounded distance around it to distance $N/2$ for all sufficiently large $N$. Indeed opening it gives a simple primal crossing through it, and closing it gives a surrounding closed-dual circuit through its dual. These can meet only at that crossing edge. Their four arms alternate and run through the bulk neighborhood. The test on any buffered subannulus away from the pivotal edge uses the same bonds in either state of the edge.

For distinct $e_1,\ldots,e_k\in\mathcal B$ use their midpoints $x_i$ with distances
$$
                     d(i,j)=\max(1,\|x_i-x_j\|_\infty).
$$
Choose a minimum spanning tree $\mathcal T$ by Kruskal's algorithm, breaking ties deterministically. We prove
$$
   \mathbb P_t(e_1,\ldots,e_k\text{ all pivotal})
       \le C_K^k\,\pi(N)\prod_{ij\in\mathcal T}\pi(d(i,j)).           \tag{M2}
$$

The algorithm gives a binary merger tree of clusters. A singleton has birth scale $b_C=1$. Any other cluster $C$ is born at the length $b_C$ of its joining edge. Its death scale $d_C$ is the birth scale of its parent, with $d_C=10N$ at the root. Write $S_C$ for the sum of all internal tree edge lengths, zero for singletons. This bounds the cluster diameter. Take any representative midpoint of each cluster.

Around the representative test the four arms between
$$
                   r_C=16\max(1,S_C),\qquad R_C=d_C/128
$$
when $R_C\ge2r_C$, skipping the test otherwise. One can center on the nearest lattice vertex, trimming by bounded lattice errors. Necessity follows from pivotality of the representative. The buffered annuli for all tests are disjoint.

* For incomparable clusters, their least common ancestor has joining length $b$. Every distance across its two children is at least $b$ by Kruskal's rule. Each test has buffered outer radius at most $b/64$.
* A strict descendant has representative within $S_C$ of the ancestor's representative and buffered outer radius at most $S_C/64$. Its buffer is strictly inside the ancestor's inner buffer boundary.

These separations leave room for the lattice rounding since a test requires $d_C\ge4096$. By successive conditioning the probability of all the tests is bounded by the product of their annular costs. By (M1) the cost at a cluster, including a skipped one with cost one, is bounded by
$$
             C_K\frac{\pi(d_C)}{\pi(b_C)}
             \left(\frac{\min(d_C,\max(1,S_C))}{b_C}\right)^\alpha .
                                                                    \tag{M3}
$$
Indeed in a tested annulus the extra factor accounts for increasing its inner radius from the birth scale. For a skipped annulus, $d_C\le4096\max(1,S_C)$, so the lower bound in (M1) gives (M3).

There is only an exponential loss in multiplying the last factors, even for long, thin clusters. For every nonsingleton put $x_C=S_C/b_C\ge1$ and $t_C=d_C/b_C\ge1$. Then
$$
 \log\min(x_C,t_C)\le x_C-x_C/t_C,\qquad
 x_C=1+\sum_{D\text{ nonsingleton child of }C} x_D/t_D .
$$
For the inequality put $z=\min(x_C,t_C)$ and use $\log z\le z-1\le x_C(1-1/t_C)$. Summing gives $\sum_C \log\min(x_C,t_C)\le k-1$. The singleton factors are one. Finally each merger length appears twice at the deaths of the two children and once in the denominator at the birth of their parent. The product of the $\pi$ ratios in (M3) is therefore $\pi(10N)$ times the stated product over $\mathcal T$. This proves (M2), including $k=1$.

## 2. Exponential integrability

Uniformly at a fixed edge location $i$,
$$
               \sum_{j\in\mathcal B}\pi(d(i,j))\le C M_N .
$$
Indeed a dyadic shell at radius $r\le N$ contributes at most $Cr^2\pi(r)\le C M_N(r/N)^{2-\alpha}$ by (M1), and the region from $N$ to $10N$ costs $O(M_N)$. In the factorial moment of $Y$, sum (M2) over ordered distinct sites, majorizing the chosen tree by a sum over all labeled trees. For each tree sum from its leaves, allowing repeated locations in this upper bound. Each removed leaf costs $C M_N$. The last location costs $O(N^2)$ and the factor $\pi(N)$ is still available. By the labeled tree count $k^{k-2}$ for $k\ge2$,
$$
                E_t[(Y)_k]\le k!(C_K M_N)^k .
$$
Here $(Y)_k$ is the falling factorial. Since $\inf_N M_N>0$ by (M1), the expansion in powers of $e^{\lambda/M_N}-1$ now gives a $\lambda_K>0$ with
$$
                 \sup_{N,w,\,0\le t\le K/M_N}
                    E_t\exp(\lambda_K Y/M_N)\le 2.                  \tag{M4}
$$
Reduce $\lambda_K$ to include finitely many small $N$ if necessary.

## 3. Russo's formula with a spin event

For an arbitrary event $E_N$ measurable in the spins, set
$$
             u(s)=\mathbb P_{s/M_N}(E_N\cap A^c),
                       \qquad 0\le s\le K .
$$
Conditionally on the spins the retained bonds are independent with probabilities $p_e(t)=p_c e^{-tw_e}$ on equal-spin edges, zero otherwise. The event $A$ uses only finitely many edges. Differentiating the finite product law and averaging gives
$$
       u'(s)=M_N^{-1}\sum_{e\in\mathcal B}
                 E_t[1_{E_N} w_e p_e(t)1_{\{e\ {\rm pivotal}\}}]
          \le \frac{E_t[1_{E_N\cap A^c}Y/M_N]}{1-p_c},
               \qquad t=s/M_N .                                    \tag{M5}
$$
Indeed given the spins and other edges, pivotality does not use the state of $e$, and on pivotality failure of $A$ has probability $1-p_e(t)\ge1-p_c$. This is where conditional independence is needed.

By Jensen on $E_N\cap A^c$ and the **unconditional** estimate (M4),
$$
                u'(s)\le C_K u(s)\log(2/u(s)).
$$
The inequality gives
$$
              u(s)\le 2\big(u(0)/2\big)^{\exp(-C_Ks)}.             \tag{M6}
$$
For positive $u$ integrate the inequality for $\log(2/u)$, and if $u(0)=0$ take a limit from the first positive values. In particular vanishing failure probability on any sequence of spin events transfers uniformly over the stated deletion interval for each fixed $K$.

If the separate crossing estimate supplies profiles $w$ with
$\lim_{K\to\infty}\limsup_{N\to\infty}\mathbb P_{K/M_N}(A)=0$,
then $\mathbb P_0(E_N\cap A^c)\to0$ implies $\mathbb P_0(E_N)\to0$. Indeed the spin marginal is unchanged and we may first apply (M6) for fixed $K$, then let $K$ increase. In particular, with $E_N=\{\mathbb P_0(A\mid\text{spins})\ge1-\epsilon_N\}$ for any $\epsilon_N\downarrow0$, such events have vanishing probability.
