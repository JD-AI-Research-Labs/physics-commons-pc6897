# A bound on the sum of squared deletion effects

In the critical plus domain of the question let $\sigma$ be the spins. All probabilities with subscript $\sigma$ are over independent fresh bond variables given those spins. They may be realized with independent uniforms on **every** edge, keeping it only if the spins match and the uniform is at most $p_c$. In this section the mesh $a$ tends to zero before the spatial resolution $\delta$ tends to zero. Work in a fixed compact subset of the interior enlarged by a small fixed buffer.

## 1. Conditional barriers

In a square ring with inner radius $r$ and outer radius $4r$, let $D$ be absence of a retained open path across the ring, ignoring its sign. Here and below retained means present in the ordinary Edwards–Sokal sample, without any extra deletion, unless explicitly specified. Use the incident edges at the inner and outer cuts as needed. For every $b>0$ there is $h>0$ such that
$$
      P\big(P_\sigma(D)<h\big)\le b                                \tag{9}
$$
for $r/a$ sufficiently large. This holds also conditionally on arbitrary spins outside a square of radius $8r$ with the same center, with the whole larger square in the domain.

Indeed, work first in the infinite-volume critical model, and suppose on a subsequence of lattice radii $N\to\infty$ the spin events $E_N=\{P_\sigma(D)<h_N\}$ have probability bounded below by $b$ with $h_N\to0$. Then $P_0(E_N\cap D)\to0$. By [the pivotal moment and transfer bound](moments.md), for each fixed $K$ we still have $P_{K/M_N}(E_N\cap D)\to0$ for the deletion in the middle band of the ring, now reading $D$ on the additionally thinned bonds. Since spins are unchanged, the radial crossing has liminf probability at least $b$ for every $K$. This contradicts [the vanishing estimate (5)](thinning.md). Transport this result by the [interior spin density bound](domination.md). The conditional barrier probability depends only on the spins at the ring and its cut edges. Use integer radii by taking $N=\lfloor r/a\rfloor$ with center at a nearby lattice site.

Here is a useful uniform version. For $O(\delta^{-2})$ prescribed centers and a band of radii from $C\delta^v$ to $c\delta^u$ where $0<u<v$, use radii increasing by factors of 32. For fixed $u,v$ and any $L$ one can choose $h>0$ so that, except on a spin event of probability at most $O(\delta^L)$, at least half the radii at **every** center have barrier probability at least $h$. Indeed there are $m=(v-u)\log(1/\delta)/\log 32+O(1)$ radii. Reveal the rings from the outside inward. For any specified sublist the chance that all its tests fail is at most $b$ to the power of its size by (9). Sum $2^m b^{m/2}$ over the centers and choose $b$ sufficiently small. The band is fixed before $a\to0$ so the minimum lattice radius presents no problem.

## 2. Revelation of a crossing

Fix any one signed crossing $A$ of a compact interior quad with two disjoint opposite terminal sides, at positive distance from each other. Use the graph of that crossing. All we require is that a witness path stays in a fixed interior compact set and connects two prescribed sets at distance bounded below. For grid squares of side $\delta$ in a fixed bounded region around this set, index their centers by $i$. Let $A_i^0$ be the same test with all edges meeting the square of radius $4\delta$ at $i$ removed. Set
$$
           q_i(\sigma)=P_\sigma(A)-P_\sigma(A_i^0)\ge0 .
$$
We will prove
$$
             \lim_{\delta\downarrow0}\limsup_{a\downarrow0}
                           E\sum_i q_i(\sigma)^2=0 .              \tag{10}
$$
Centers outside the interior buffer can be omitted whenever their deletion has no effect.

First apply §1 with radii from $C\delta^{1/2}$ to $c\delta^{1/4}$, and $L=5$. On the good spin event the conditional probability of an arm crossing *every* such ring at a given center is at most $(1-h)^{m/2}\le C\delta^{\xi}$ for some fixed $\xi>0$. This uses the conditional independence of disjoint bond sets. It applies simultaneously at all centers. Decrease $\xi$ to be at most $1/4$.

Given these spins, compute $A$ by picking a uniform level of the distance to the first terminal set, between one third and two thirds of a fixed lower bound on the separation. Start at all vertices within two mesh steps of the level, and explore all their components in the quad of the desired sign. Test whether any component meets both terminals. This decides the crossing because the distance changes by at most one mesh step on each edge. At any center the probability of querying *any* bond within $\delta^{1-\eta}$, $0<\eta<1/4$, is at most $C\delta^\xi$. Indeed either the level is within $O(\delta^{1/4})$ of the center's distance, or the exploration has an arm through the preceding band. The estimate includes edges queried at the frontier of an explored cluster.

Now fix $\eta>0$ with $2\eta<\xi$. Apply §1 again to the band from $10\delta$ to $\delta^{1-\eta}/10$ with $L=5$. On the new good event choose one qualifying barrier $D_i$ at each center by any fixed ordering. The new lower bound $h'>0$ may depend on $\eta$. For sufficiently small $\delta$ a crossing visiting the deletion square has to cross the chosen ring at least once, since its two terminals cannot both be inside the outer square. Thus $A=A_i^0$ on $D_i$. Conditional positive association for the independent uniforms, with the order in which being open is increasing, gives
$$
   \operatorname{Cov}_\sigma(1_A,1_{D_i^c})
       =P_\sigma(A)P_\sigma(D_i)-P_\sigma(A_i^0\cap D_i)
       \ge h' q_i(\sigma).                                        \tag{11}
$$
This works even on the sides of the quad. The barriers use the ambient graph.

## 3. Orthogonality on disjoint rings

Color the grid with $O(\delta^{-2\eta})$ colors so that the squares of radius $\delta^{1-\eta}$ of centers of the same color are disjoint, including their bonds. Conditional on the fixed spins the random input of the barriers of one color forms disjoint independent blocks. Upon the first query in a block give the algorithm the whole block, using that information only when the original algorithm would ask. Keep all other variables independent. For one color let $X_i=1_{D_i^c}-P_\sigma(D_i^c)$, $b_i=E_\sigma[1_A X_i]$ and $I$ be the indices of blocks read. Then
$$
    \sum b_i^2=E_\sigma[1_A\sum_{i\in I} b_i X_i]
       \le \big(\sum b_i^2 E_\sigma[X_i^2] P_\sigma(i\in I)\big)^{1/2}.
$$
The unread terms have mean zero given the output and the transcript. The read terms are martingale differences in order of revelation, since each first query is chosen before seeing its block. This proves the inequality directly including the random choice of level. Thus $\sum b_i^2\le C\delta^\xi$. By (11) and summing over colors we obtain (10) with upper bound $C_\eta\delta^{\xi-2\eta}$ on the good spin events. On their complement use the deterministic $O(\delta^{-2})$ bound and the $O(\delta^5)$ exception probability.

The same estimate holds for the absolute change of a conditional expectation of any bounded function of finitely many signed crossing indicators upon deleting the indicated edges. Indeed couple with the same uniforms. Each indicator is increasing under addition of its allowed edges. Use the union bound on the changes and Cauchy–Schwarz over the finite list.
