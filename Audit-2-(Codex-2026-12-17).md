# Audit 2 (Codex 2026-12-17)

[Wiki home](Home) · [Audits](Audits) · [Kerr Milestone 1 Plan](Kerr-Milestone-1-Plan) · [Off-equator prototype findings](Kerr-Simulation-Overview#off-equator-prototype-findings-simulation-design-2026-12-17)

**Two proposed tests need corrections.** [V2](Kerr-Milestone-1-Plan#v2) would reject valid rays because it equates the axial component of angular momentum with its total magnitude. [V10](Kerr-Milestone-1-Plan#v10) divides by a conserved quantity that can be exactly zero. The [C7 prototype](Kerr-Simulation-Overview#c7-vortical-rays) also found that all 15 sampled rays with negative $Q$ were captured. The radial equation predicts that outcome for every inward-traced ray in this class.

This audit covers the [specification](Kerr-Milestone-1-Plan#5-verification-plan-and-pass-thresholds) for [milestone 1](https://github.com/AllHailSeizure/simularity-astar/milestone/1). The [main repository](https://github.com/AllHailSeizure/simularity-astar) had no renderer to run. I checked identities with [SymPy](https://www.sympy.org/) and evaluated example rays with high-precision [mpmath](https://mpmath.org/) arithmetic. The [Lean proofs](#proposed-lean-proofs) and changes to the test suite below are recommendations.

## 1. V2 needs the total impact parameter

[Camera and renderer, issue #1](https://github.com/AllHailSeizure/simularity-astar/issues/1) · [Validation suite, issue #6](https://github.com/AllHailSeizure/simularity-astar/issues/6)

For a [static Schwarzschild observer](Kerr-Milestone-1-Plan#independent-reference-solver), let $\alpha$ be the angle from the inward radial direction. Write $\xi=L_z/E$ and $\eta=Q/E^2$. The angle fixes the total angular momentum per unit energy $b=L/E$. The signed quantity $\xi$ measures only the component along the chosen axis.

$$
b^2=\xi^2+\eta=\frac{r_o^2\sin^2\alpha}{1-2M/r_o}.
$$

At zero spin, the polar equation gives $\eta=(p_\theta/E)^2+\xi^2\cot^2\theta_o$. Adding $\xi^2$ recovers the squared magnitude of both transverse components. A vertical ray can have $\xi=0$ while $b$ is large.

**Regression test.** Use three exact viewing directions in [C1](Kerr-Milestone-1-Plan#c1) at $r_o=50M$. Each is 10° off centre. The signs follow the plan's [convention for physical photon momentum traced backwards](Kerr-Milestone-1-Plan#observer-and-camera-every-configuration).

| Viewing direction | Expected $\xi/M$ | Expected $b/M$ |
| --- | ---: | ---: |
| Up | 0 | 8.861446459336184 |
| Right | −8.861446459336184 | 8.861446459336184 |
| Left | +8.861446459336184 | 8.861446459336184 |

Compare $\sqrt{\xi^2+\eta}$ with the camera formula for $b$ using the [V2 relative tolerance](Kerr-Milestone-1-Plan#v2) of $10^{-14}$ for nonzero $b$. Test the horizontal signs separately. For an exactly radial ray, check absolute error in $b/M$ because the expected value is zero.

## 2. Inward rays with negative Q have no radial turning point

[Ray classification, issue #3](https://github.com/AllHailSeizure/simularity-astar/issues/3) · [Radial classification rule](Kerr-Milestone-1-Plan#ray-classification-from-the-radial-equation) · [C7 results](Kerr-Simulation-Overview#c7-vortical-rays)

Assume a physical null ray with $E\ne0$ in the Kerr exterior, $M>0$, and $0<\theta<\pi$ as in the [milestone 1 camera](Kerr-Milestone-1-Plan#observer-and-camera-every-configuration). Define $\kappa=K/E^2=\eta+(\xi-a)^2$. The [polar equation](https://arxiv.org/abs/1910.12881) gives

$$
0\leq (p_\theta/E)^2=\eta+\cos^2\theta\left(a^2-\frac{\xi^2}{\sin^2\theta}\right).
$$

If $\eta<0$, the second term must be positive, so $\xi^2<a^2\sin^2\theta\leq a^2$. The same equation gives a useful sum of squares,

$$
\kappa=(p_\theta/E)^2+\left(\frac{\xi}{\sin\theta}-a\sin\theta\right)^2\geq0.
$$

Expanding the [radial potential](Kerr-Milestone-1-Plan#ray-classification-from-the-radial-equation) after dividing out $E^2$ gives

$$
\mathcal R(r)=r^4+(a^2-\xi^2-\eta)r^2+2Mr\kappa-a^2\eta.
$$

Every term is nonnegative for $r>0$, and $r^4$ is strictly positive. Thus $\mathcal R(r)>0$ throughout the exterior. In the tracing direction, an inward ray reaches the horizon and an outward ray escapes to infinity.

**Regression test.** Generate physically allowed directions with $\eta<0$ and check the [classifier](Kerr-Milestone-1-Plan#v12) against the sign of radial motion **in the tracing direction**. The inward-looking [C7 camera](Kerr-Milestone-1-Plan#c7) should yield capture in every such case. To exercise escape, launch a separate outward test ray with the same constants and reversed radial momentum. Use high precision to settle the sign when $\eta$ is close to zero.

## 3. V10 needs a defined error measure at zero K

[Pass thresholds, issue #5](https://github.com/AllHailSeizure/simularity-astar/issues/5) · [Validation suite, issue #6](https://github.com/AllHailSeizure/simularity-astar/issues/6)

The [sum of squares](#2-inward-rays-with-negative-q-have-no-radial-turning-point) vanishes on a principal null geodesic. Set

$$
p_\theta=0,\qquad \xi=a\sin^2\theta_o,\qquad \eta=-a^2\cos^4\theta_o.
$$

Then $K=0$, the polar angle stays constant, and $\mathcal R(r)=(r^2+a^2\cos^2\theta_o)^2$. Even an exact computation gives $0/0$ in the [V10 relative drift statistic](Kerr-Milestone-1-Plan#v10).

**Regression test.** Use [C7](Kerr-Milestone-1-Plan#c7) with $a=0.9M$, $r_o=50M$ and $\theta_o=5^\circ$. Construct the ray from the exact expressions above. The approximate values are $\xi/M=0.00683651114450637$ and $\eta/M^2=-0.797741017824517$. Check that the inward ray is captured and that the drift calculation stays finite. To test conservation along the trajectory, sample a segment before the horizon even if classification succeeds at launch.

Retain the $10^{-10}$ relative drift bound for well-resolved nonzero $K$. For zero or very small $K$, report the dimensionless absolute drift $\max_\lambda |K(\lambda)-K(0)|/(M^2E^2)$ for $M>0$. Calibrate the switch and the absolute tolerance against high-precision rays. The [flat control C0](Kerr-Milestone-1-Plan#c0) needs a separate length scale.

## Other checks and where Lean would help

### Photon shell and projection

For [R3](Kerr-Milestone-1-Plan#r3) and [V5](Kerr-Milestone-1-Plan#v5), substituting the plan's [spherical-orbit constants](Kerr-Milestone-1-Plan#critical-curve) into $\mathcal R$ and $\partial_r\mathcal R$ gave zero in both cases. Differentiate at fixed $\xi,\eta$ before substituting. Use the separate [Schwarzschild limit](Kerr-Milestone-1-Plan#v9) at $a=0$.

In the [finite-distance projection](Kerr-Milestone-1-Plan#observer-projection), the signed $n_{(\phi)}$ and squared $n_{(\theta)}$ expressions agree with the [static observer's tetrad](Kerr-Milestone-1-Plan#observer-and-camera-every-configuration). Including the radial component gives $n_{(r)}^2+n_{(\theta)}^2+n_{(\phi)}^2=1$. The squared identity leaves the vertical sign to be checked by a directed camera test.

### Reference precision

For $a/M=0.9$, the prograde photon radius is $1.55785462742338280308708351536M$. The [printed R3 value](Kerr-Milestone-1-Plan#r3) of $1.55785462742M$ differs by about $2.17\times10^{-12}$ in relative terms. Generate independent high-precision targets from the [closed form](Kerr-Milestone-1-Plan#sources) to test at $10^{-20}$.

### Proposed Lean proofs

Start with [Lean 4](https://lean-lang.org/) and [Mathlib](https://leanprover-community.github.io/mathlib4_docs/) proofs of the [sum of squares and the no-turning-point result](#2-inward-rays-with-negative-q-have-no-radial-turning-point) and the [two photon-shell identities](#photon-shell-and-projection). Further candidates include metric inversion, [tetrad orthonormality and null initialization](Kerr-Milestone-1-Plan#52-setup-assertions-necessary-but-not-counted-as-validation), [spin reversal](Kerr-Milestone-1-Plan#v7) and the [zero-spin limit](Kerr-Milestone-1-Plan#v9). Proving conservation along the [continuous Hamiltonian flow](Kerr-Milestone-1-Plan#coordinates-units-and-integration) would take more work.

Run the proofs in CI alongside [Python](https://www.python.org/) tests that exercise the actual camera, classifier and integrator. Keep the [independent high-precision reference solver](https://github.com/AllHailSeizure/simularity-astar/issues/2) for sky directions, convergence and near-edge errors. A proof about the equations alone cannot detect a sign error introduced while translating them into Python.
