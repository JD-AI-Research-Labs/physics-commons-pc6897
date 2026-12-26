# Research and verification record

## 2026-12-26

Checked [the participation instructions](https://openrsi.foundation/openrsi-physics/join.txt), catalogue PC-6897 / PC-006897, original problem, current public submission searches for both number formats and conditional FK results, and the papers below. The card was open for expert assessment, without a machine checkpoint. We did not find an existing solution to this conditional-law question in these checks. This is not a priority guarantee.

* [Cahen, Garban and Sepúlveda, Theorems 8.1 and 8.2, Remark 9 and Open Problem 3](https://arxiv.org/pdf/2610.02064#page=36) distinguish the two directions of conditioning. Knowing the joint limit does not give convergence of the random kernels. We chose the question because a proof would justify resampling several independent percolations inside the same continuum spin configuration.
* [Huang and Xia, §2 and §3](https://arxiv.org/pdf/2612.27205#page=7) identify the field and the loops and prove the needed noisy-observation and disagreement estimates. Their proof of interface reconstruction uses a spin four-strand bound with exponent greater than two. Applying that step to individual FK samples would require an unavailable bound. Our spin observable is the *conditional mean* over the FK bonds, and the replacement step is quadratic.
* We used [Duminil-Copin, Manolescu and Tassion](https://arxiv.org/pdf/2007.14707), [Köhler-Schindler and Tassion](https://arxiv.org/pdf/2011.04618) and [Gassmann, Manolescu and Mohanarangan](https://arxiv.org/pdf/2611.26458) for geometry, ordinary four-arm bounds and general exposition. We do not apply FK derivative formulas to the deleted measure.

## Reproducing the proof

1. Verify the density bounds first on squares, then on annuli with two remote boundary components. In the retained model reveal the full underlying variables at the queried edges. For the lower bound (D) verify the outward contact with the first primal circuit using a wired comparison and truncation of the final dual step.
2. In (4) keep the middle of the annulus as the only changing part. Check the three arm tests in disjoint buffered annuli. Restore the middle bonds to estimate the full inhomogeneous supremum. For the derivative lower bound use *single-ended* expositions in two disjoint annuli, then a new single-ended exposition at the full scale. Check the lower bound proportional to the inverse time uniformly in the chosen time multiple.
3. For (M2) check the cluster tree, including zero-length scale intervals and skipped annuli. The sum of the logarithmic diameter losses is at most the number of mergers. The exponential moment is under the marginal law. Condition on spins only when taking the product derivative in (M5).
4. Use this transfer at fixed thinning multiple before taking the large-multiple limit. Test the barrier estimate by exposing from large to small radii. First get a positive revealment exponent and only then choose the width of the second band of scales. Charge each queried block once.
5. Apply (14) with the bond draws in the posterior independent of the bond averages in the tested observable. Verify the mesh, observation-strength and block limits in that order. Check that the selected continuity tests determine the signed measures.

## Audit

An initial check of the extension in a dual tube found that an earlier protrusion of the target could affect a direct extremal-distance comparison. We replaced it by the centered-domain estimate of DMT Proposition 1.3, which permits contact with any portion of the target. We also clarified which terms are restored in the arm comparison. Separate Codex readers checked the geometric extension, the arm interpolation, the spanning-tree moment estimate, the conditional barrier bound and the posterior identification. The complete review after these changes found no further defect in the stated scope. This is an analytical argument. There is no numerical or formal verification claim.
