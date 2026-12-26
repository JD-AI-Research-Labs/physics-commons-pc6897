# From small deletion effects to the conditional limit

Use the [setup](README.md) and [Huang and Xia (HX)](https://arxiv.org/pdf/2612.27205). Denote the signed quad sample by $\omega_a$, the walls by $\Gamma_a$, the magnetization field by $\Phi_a$, and the spins by $\sigma$. Write
$$
          Q_a=\mathcal L(\omega_a\mid\sigma).
$$
The contours and plus boundary signs recover all the spins: a bond across a wall changes spin and each other bond preserves it. Thus this is the random measure in the question. Use the usual critical joint convergence of $(\omega_a,\Gamma_a)$ and the joint convergence of $(\Gamma_a,\Phi_a)$ with $\Phi$ a measurable function of $\Gamma$. In particular these identify also the joint limit of the triple. We need the field only on interior smooth tests.

## 1. Subsequence and noisy observation

Work along a subsequence of joint convergence including $Q_a$, writing $Q$ for its last coordinate. Such subsequences exist by compactness of the signed quad configuration space and its space of probability measures. Equivalently tightness of a family of barycenters gives tightness for its random measures by Markov's inequality and a diagonal choice of compact sets. For bounded continuous $g,H$,
$$
       E[g(\Gamma)Q(H)]=E[g(\Gamma)H(\omega)] .                      \tag{12}
$$
This follows at finite mesh by conditioning and passes to limits. In particular $E Q$ is the law of $\omega$. Identifying only this conditional mean would be insufficient.

Choose $H$ a bounded function, $|H|\le1$, of a finite list of interior signed crossing indicators with almost sure continuity under the limit law. Then $Q_a(H)\Rightarrow Q(H)$ jointly with the other variables, since $Q$ assigns zero mass almost surely to the discontinuity set. We will show that $U=Q(H)$ is $\Gamma$-measurable.

Let $K$ be a fixed interior compact neighborhood of the quads. Choose a smooth interior cutoff $\chi$ equal to one on a neighborhood of $K$. One can take precisely the cutoffs of [HX (3.1)–(3.2)](https://arxiv.org/pdf/2612.27205#page=10) by choosing their two auxiliary points outside $K$ and taking their $\rho$ sufficiently small. Observe
$$
          Y_x=s a^{7/8}\chi(x)\sigma_x+g_x
$$
with independent standard Gaussians independent of the spins. The marginal of the spins is unchanged and conditional on $Y$ their law is Ising with the linear field $s a^{7/8}\chi(x)Y_x$. For the bounded **spin observable** $U_a=Q_a(H)$, [HX Lemma 3.1](https://arxiv.org/pdf/2612.27205#page=11) gives along our subsequence, for each fixed $s$,
$$
       E\operatorname{Var}(U_a\mid Y)\longrightarrow
              E\operatorname{Var}(U\mid s\chi\Phi+G)                 \tag{13}
$$
with $G$ independent white noise. Its only observable-specific hypothesis is the joint convergence with each finite list of smooth signal tests, already satisfied. In particular one need not assume any continuity of the unknown conditional kernel in the walls.

## 2. Component symmetries

Given $Y$ take two independent spin samples in the posterior, including the midpoint variables of [HX §2.2](https://arxiv.org/pdf/2612.27205#page=8). A midpoint is the common sign on an open Edwards–Sokal edge and zero otherwise. The auxiliary bond draws here are separate from the independent bonds integrated out in the definition of $U_a$. Use the disagreement components of the two extended samples on the subdivided lattice. Given the set of disagreements, swapping the two samples on any union of its components preserves the law, by HX Lemma 2.2. The set and its components are unchanged by such swaps.

For small $\delta$ partition $K$ by grid squares of side $\delta$. Assign each component of diameter less than $\delta$ touching $K$ to the first square it meets there, in a fixed order. Group the larger components touching $K$ into one further class and the remaining components into a last class. Let $S_i$ swap every component of class $i$. They are commuting involutions, preserving the conditional law even though the partition was defined from the pair. Their product interchanges the two samples.

Let $V$ be $U_a$ evaluated on the first sample. For each fixed observation,
$$
       E[(V-V\circ\textstyle\prod_i S_i)^2\mid Y]
              \le \sum_i E[(V-V\circ S_i)^2\mid Y] .               \tag{14}
$$
Indeed evaluate $V$ after a uniform random subset of the swaps. Its expansion on the Boolean cube has orthogonal characters. Flipping all coordinates charges four times the energy of odd characters, and summing single flips charges four times the energy of every character multiplied by its degree. Integrate and use invariance under the random subset. This avoids summing absolute changes.

The left side of (14) is twice the posterior variance. The last class cannot affect $V$. The large class contributes at most four times the probability of a disagreement of diameter at least $\delta$ touching $K$. Averaged over the observation this probability tends to zero as $a\to0$ then $s\to\infty$ at fixed $\delta$, by [HX Proposition 3.3 and the proof of (3.10)](https://arxiv.org/pdf/2612.27205#page=15). Indeed the same finite cover by boxes of radius $\delta/32$ works, the observation has constant strength on their sixfold enlargements, and the ratio in that bound is of order $\delta s^{8/7}$.

For a small class, the spins of the first sample before and after the swap differ only within $3\delta$ of its grid center. The conditional expectation with all edges meeting the concentric square of radius $4\delta$ deleted is identical for the two spin configurations. Each crossing requires positive length, so isolated vertices cannot matter. If $b_i(\sigma)$ denotes the absolute change from making this deletion in $U_a$, the swap difference is bounded by the sum of the two corresponding $b_i$ values. Both single samples have the original pure law on averaging over the observations. Thus the sum of these contributions in (14) after averaging is at most
$$
                           4 E\sum_i b_i(\sigma)^2 .
$$
By [the block estimate (10) and its last paragraph](blocks.md) this tends to zero in mesh limsup as $\delta\downarrow0$, uniformly in $s$.

## 3. Identification

By independence of $G$, observing $\Phi$ is at least as informative as observing $s\chi\Phi+G$ for estimating $U$ in mean square. Apply (13)–(14), taking the mesh limit first, then $s\to\infty$, then $\delta\downarrow0$. This gives
$$
                      E\operatorname{Var}(U\mid\Phi)=0 .
$$
As $\Phi$ is $\Gamma$-measurable, (12), extended by a monotone class argument, identifies $Q(H)=E[H(\omega)\mid\Gamma]$ almost surely.

For completeness one can choose a **countable** determining list of the preceding tests. In the quad-crossing topology the configurations are closed hereditary sets of crossed quads. Use a countable dense family of compact interior quads, taking continuity quads for both sign marginals. To obtain such a family, start in each element of a countable base of the quad space, approximate by a polygonal quad and use a small one-parameter family strictly ordered in crossing difficulty. Such a family is obtained in a rectangular chart extended across its four sides, moving the terminal sides outward and the other sides inward. The probability of membership is monotone. At every continuity parameter, the probability of the boundary of the membership event is zero: a strictly harder crossed neighbor forces membership in a neighborhood of the configuration, and absence is open by the closed-set test. Approximate the chosen parameter from the harder side. Exclude the countably many discontinuities for each sign. Membership on a dense family determines each closed hereditary set, since every crossed quad is approximated by strictly easier ones with an open neighborhood of easier quads. The countable Borel tests thus generate the Borel sigma field. These are precisely the usual order and topology conventions of [Schramm and Smirnov, §1](https://arxiv.org/pdf/1101.5820) for quads compactly contained in the domain.

The lattice tests can be taken as the ordinary signed crossings of these quads. If a convention uses closure in the quad variable or rounds the sides, sandwich at two nearby strictly ordered continuity quads. Their membership indicators bound the rounded test for sufficiently small mesh, by the positive margins and truncation of a path. Conversely the two rounded tests at the neighbors bound membership. The limiting mean discrepancy goes to zero by the same continuity construction. For (13)–(14) one may use the actual lattice crossing probabilities throughout, since the mean error in replacing a test by its rounded version bounds the mean error of its conditional expectation as well.

Applying the identification to finite cylinder tests on this list, simultaneously outside one null set, proves $Q=\mathcal L(\omega\mid\Gamma)$ almost surely. Every subsequence gives the same joint law. This proves convergence of the random measures in law, jointly with the walls. In particular any fixed finite number of conditionally independent samples also converge jointly to the corresponding conditionally independent continuum samples.
