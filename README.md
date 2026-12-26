# Conditional FK percolation given critical spin loops

**Proposed solution for expert review of [Physics Commons PC-6897](https://openrsi.foundation/openrsi-physics/commons/p/PC-006897/)** and [Cahen, Garban and Sepúlveda, Open Problem 3](https://arxiv.org/pdf/2610.02064#page=37) in the standard square-lattice realization.

Take a bounded Jordan domain, its ordinary square-lattice approximations of mesh $a$ with plus boundary, and the zero-field nearest-neighbor critical Ising model. Write $\Gamma_a$ for all nested spin walls and $\omega_a$ for the two signed FK quad configurations in the Edwards–Sokal coupling. Given the spins, use independent bonds of probability $p_c=\sqrt2/(1+\sqrt2)$ on equal-spin edges, with all unlike pairs closed. Use the usual leftmost contour convention. Write $(\Gamma,\omega)$ for the limiting coupling of the spin loops and signed crossings stipulated in the question. Then, in the weak probability-measure topology on the signed crossing space,
$$
     (\Gamma_a,\mathcal L(\omega_a\mid\Gamma_a))
             \Longrightarrow
     (\Gamma,\mathcal L(\omega\mid\Gamma)).
$$
The second coordinate is a **random probability measure**. In particular resampling any fixed number of independent FK bond configurations on the same lattice spins gives, in the limit, conditionally independent samples given just the continuum spin loops.

This does not require that a conditional probability be continuous as a function of its loop argument. It does not assert almost sure convergence under arbitrary couplings of the lattice walls.

## The two main points

1. Even with **all** the lattice spins given, a crossing of a fixed-shape interior annulus cannot become almost certain on a set of spin environments of positive limiting probability. We prove this using independent deletion of a small number of bonds relative to the total. The intensity is measured on the scale of the expected number of pivotal edges. Vanishing failure on any spin event persists for every fixed multiple of this intensity. In contrast the unconditional success probability becomes arbitrarily small at sufficiently large multiples.
2. Deleting all the bonds in a small box can change a *sampled* crossing whenever the box is pivotal. Summing those probabilities would be too expensive. We instead bound the sum of **squares** of changes of the *conditional probabilities*. We use this first with the independent bond variables, then with the symmetries of two samples from a posterior spin distribution.

## Reading the proof

| Step | File |
|---|---|
| Buffered density comparisons, crossing bounds and a coarse four-arm lower bound for thinned FK | [domination.md](domination.md) |
| Stability of arm probabilities at small scales using only interior changes | [arms.md](arms.md) |
| Gluing and the lower bound on the derivative of crossing failure | [thinning.md](thinning.md) |
| Uniform exponential moment for pivotal counts and transfer of small failure probabilities on spin events | [moments.md](moments.md) |
| Conditional barriers and the sum of squared deletion effects | [blocks.md](blocks.md) |
| No residual randomness of subsequential conditional kernels given the continuum loops | [posterior.md](posterior.md) |
| Source comparison, verification and audit record | [log.md](log.md) |

## Scope of inputs

We take the ordinary joint convergence of signed crossings and spin loops as given in the question, as in [Cahen, Garban and Sepúlveda, §8](https://arxiv.org/pdf/2610.02064#page=36). We use the joint spin-field and wall convergence and measurability in [Huang and Xia, (2.2), Remark 2.1](https://arxiv.org/pdf/2612.27205#page=7), specifically their square-lattice version, and their posterior estimates. The argument concerns interior quad tests, so no regularity of the limiting Jordan boundary beyond these inputs is needed. No claim is made for all discretizations or lattices. The proof uses recent preprints. It has not been formally verified or externally refereed.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the literature review, derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Referenced works retain their own licenses.
