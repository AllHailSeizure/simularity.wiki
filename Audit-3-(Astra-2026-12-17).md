# Audit 3 (Astra 2026-12-17)

[Wiki home](Home) · [Audits](Audits) · [Kerr Milestone 1 Plan](Kerr-Milestone-1-Plan) · [Off-equator prototype findings](Kerr-Simulation-Overview#off-equator-prototype-findings-simulation-design-2026-12-17)

**Status:** agreed by Nate on 2026-12-17, together with Perturabo's three additions (both-pole colatitude and explicit $\phi \to \phi + \pi$ pole crossings, locking in the V4 10× shrink rule with a 1/100-of-bound exemption plus timing both $1024^2$ passes at `atol = 1e-14`, and folding M1 and M2 into the plan and issues) and the 1% shadow-edge pixel rule for the final-render comparison. See [Resolution](#resolution) below for the adopted package.

**Verdict: retain the physical model and the $10^{-8}$-rad validation target. Revise the reference solver, numerical calibration, and several acceptance tests before treating the milestone as implementation-ready.**

I found **one critical validation gap, five high-severity findings, and several smaller specification errors**. I also isolated the cause of the unexplained C4 error and obtained substantially better near-edge results using the Hamiltonian formulation specified in the plan.

The review was entirely read-only. No files, issues, or wiki pages were modified.

## Review scope and methodology

I read the requested wiki pages, both previous audits, all nine staged issues, the prototype and diagnostic scripts, and their saved results. I independently checked the equations against the published [Gralla & Lupsasca Kerr geodesic equations](https://arxiv.org/pdf/1910.12881) and [Bozza strong-deflection expansion](https://arxiv.org/pdf/gr-qc/0208075).

I also performed the following calculations in memory.

- Independently evaluated the Kerr reference using a factored radial potential and a Jacobi elliptic-function solution for polar motion.
- Recomputed all 288 saved C3/C4 edge and supplementary rays.
- Recomputed the 1,022 escaped ordinary random directions in the four `results_C*.json` files.
- Tested all 38 escaped C7 small-$|\xi|$ stress rays.
- Tested 1,728 new near-edge directions covering C1–C9, 64 position angles and three offsets.
- Compared independent radial-potential and projected-photon-shell classifications across both complete pixel grids for C1–C9.

These are independent numerical experiments using the available scratch environment. They do not constitute a run of a finished M1 renderer.

### Citation key

All line references below refer to the staged files.

| Abbreviation | File |
|---|---|
| Plan | `simulation-design/wiki/Kerr-Milestone-1-Plan.md` |
| Overview | `simulation-design/wiki/Kerr-Simulation-Overview.md` |
| Audit 2 | `simulation-design/wiki/Audit-2-(Codex-2026-12-17).md` |
| Issues | `astra-review/kerr-m1-issues.md` |
| `offeq/` | `simulation-design/offeq/` |
| `offeq-edge/` | `simulation-design/offeq-edge/` |
| `proto.py` | `simulation-design/proto.py` |

---

# Critical

<a name="c1"></a>

## C1. The reference solver can pass R1–R4 while producing incorrect Kerr sky directions

**References:** Plan §2, lines 86–91; §5.1, lines 199–206; Issues #2, lines 91–105; #6, lines 372–385; `offeq/ref.py:163–270`.

The reference self-checks do not exercise a single complete, nonzero-spin Kerr sky-direction calculation against an independent known answer.

| Check | What it exercises |
|---|---|
| R1 | Schwarzschild deflection |
| R2 | Schwarzschild strong-deflection limit |
| R3 | Algebraic spherical photon-orbit identities |
| R4 | Two reference paths at zero spin |

For example, the reference could reverse the sign of the radial frame-dragging contribution

$$
\frac{aP}{\Delta}-aE
=\frac{a(2MrE-aL_z)}{\Delta}
$$

and still pass all four checks. The term vanishes at $a=0$, and R3 never integrates it.

The same blind spot exists for errors in Kerr polar-motion inversion, accumulated polar periods and the combination of the radial and angular azimuth integrals.

This is consequential because the reference is the authority for V3, V4 and V13. I found an actual reference error that survives the existing precision-convergence check, detailed in the bonus section.

### Fix

Add **R5 — complete Kerr lens-map reference checks**, including equatorial, inclined, multiple-turning-point and spin-reversed rays.

The following independently calculated values are suitable starting fixtures. Here $M=1,\phi_o=0$, $x,y$ are the continuous pinhole coordinates in Plan §2, and $\phi_\infty$ is unwrapped.

| Configuration | $x$ | $y$ | $\theta_\infty$ | $\phi_\infty$ |
|---|---:|---:|---:|---:|
| C3 | 0.2 | 0 | 1.570796326794897 | 3.653524646492817 |
| C5 | −0.2 | 0 | 1.570796326794897 | −3.653524646492817 |
| C4 | 0.8 | 0 | 1.570796326794897 | 4.306769405211392 |
| C6 | 0.2 | 0.1 | 2.224071138588914 | 3.518663482525494 |
| C7 | 0.2 | 0.1 | 2.882922289998577 | 4.831790922257473 |
| C9 | 0.2 | 0.1 | 2.212654221801165 | 3.485980194653607 |

I obtained stable values using exact decimal input parameters and independently increased working precision.

Generate and preserve higher-precision versions of these fixtures with a mathematically distinct implementation. Require agreement before the reference can certify the renderer.

---

# High

<a name="h1"></a>

## H1. The prototype used to calibrate M1 integrates a different dynamical system from the specified Hamiltonian renderer

**References:** Plan §2, line 47; §4, lines 167–183; Issues #1, line 26; `offeq/proto2.py:40–73,79–101`; `proto.py:23–48`.

The plan specifies covariant canonical momenta. The off-equator prototype actually evolves

$$
v=\Delta p_r=\frac{dr}{d\tau}
$$

in Mino time, together with

$$
\frac{dv}{d\tau}=\frac12R'(r)
=2rEP-(r-M)K.
$$

That equation is correct for $v$. The comments at `proto2.py:45–46` incorrectly identify it as the equation for $p_r$.

The relationship is

$$
\frac{dp_r}{d\tau}
=\frac{R'/2-\Delta'v^2/\Delta}{\Delta}.
$$

The exact solutions coincide on the constraint surface. The numerical systems have very different error propagation. In particular, integrating $r''=R'/2$ does not enforce $v^2=R$, and the accumulated radial first-integral error becomes consequential near periapsis.

### Measured consequence

I compared the existing prototype against an implementation using the canonical affine-parameter equations in `proto.py:23–41`, with the physical photon traced backwards and a regular continuation to infinity.

Both used `rtol=1e-13`, `atol=1e-10`.

| Ordinary escaped sample | Existing prototype error | Canonical Hamiltonian error |
|---|---:|---:|
| C3, JSON index 51 | $1.65\times10^{-8}$ | $2.18\times10^{-11}$ |
| C6, index 51 | $1.96\times10^{-8}$ | $2.29\times10^{-11}$ |
| C7, index 165 | $2.42\times10^{-8}$ | $7.20\times10^{-10}$ |
| C9, index 51 | $1.38\times10^{-7}$ | $6.71\times10^{-11}$ |

Across the 1,022 ordinary directions, the scratch Mino-time prototype failed V3 five times. The canonical implementation passed all 1,022 angular comparisons.

**Fix:** Calibrate M1 against the actual canonical state and equations intended for #1. Rename the prototype's radial state $v$, correct its derivation, and report the radial first-integral residual separately when comparing formulations.

Do not use the current off-equator prototype measurements to establish the attainable precision of the planned renderer.

---

<a name="h2"></a>

## H2. The agreed absolute tolerance causes V10 and V11 failures even in the specified Hamiltonian formulation

**References:** Plan lines 47, 183, 195, 232–233; Issues #1, line 26; #5, lines 299–301, 311; #6, lines 372–376; `proto.py:48,108–113`.

SciPy controls estimated local errors using a scale approximately equal to

$$
\mathrm{atol}_i+\mathrm{rtol}|y_i|.
$$

See the [SciPy integration documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html).

At the proposed validation settings, any state component with magnitude below $10^3$ is predominantly controlled by the absolute tolerance. This includes essentially all angular variables and canonical momenta in ordinary M1 rays.

The original prototype that informed the plan used `atol=rtol*1e-3`, which is a substantially different numerical regime.

### Independent results

I measured the maximum constraint violations on the incoming trajectory, through the radial turning region, using the canonical formulation.

| Configuration | Ordinary escaped rays | V11 failures at `atol=1e-10` | Maximum $\lvert g^{\mu\nu}p_\mu p_\nu\rvert/E^2$ |
|---|---:|---:|---:|
| C3 | 255 | 19 | $6.33\times10^{-10}$ |
| C6 | 255 | 14 | $3.14\times10^{-10}$ |
| C7 | 256 | 10 | $2.62\times10^{-10}$ |
| C9 | 256 | 13 | $2.93\times10^{-10}$ |

There were **56 V11 failures**, plus two incoming V10 failures in C7.

Repeating the experiment with `rtol=1e-13`, `atol=1e-14` eliminated all those failures. The largest incoming Hamiltonian residual across these ordinary samples was approximately $1.64\times10^{-13}$.

### Additional normalization defect

`proto.py:57,113` reports

$$
|H|/E^2=\frac{|g^{\mu\nu}p_\mu p_\nu|}{2E^2}.
$$

V11 requires the full contraction. The original prototype's reported Hamiltonian numbers must therefore be doubled when used as V11 evidence.

**Fix:**

- Use `atol=1e-14` as a new validation candidate for the canonical state, or calibrate component-specific absolute tolerances.
- Fix the photon normalization, for example $-p\cdot u_o=1$, so absolute momentum tolerances are reproducible.
- Store and test the full V11 residual with a consistent factor of two.
- Retain independent calibration for the pole-sensitive cases.

---

<a name="h3"></a>

## H3. The reference solver loses the azimuthal jump on exact meridional rays, including Schwarzschild tests

**References:** Plan lines 46, 224–226, 272, 282; Issues #2, lines 92–104; #6, lines 373–375; #7, lines 412–423; `offeq/ref.py:89–95,188–223,253–270`.

This is a separate defect from C7's known near-pole integration problem.

For $L_z=0$, a ray can traverse the polar axis even when the observer is equatorial. In standard spherical or BL angular coordinates, continuation across the axis requires

$$
\phi\longrightarrow\phi+\pi
$$

when $\theta$ is folded back into $[0,\pi]$.

The scratch reference folds the polar motion but calculates

$$
\phi_\infty=-(\Phi_r+L_zS).
$$

At $a=0,L_z=0$, this gives zero azimuth throughout. It misses every pole-crossing jump.

### Reproduction using an existing V2 direction

C1, looking straight up by $10^\circ$.

The independently calculated orbital-plane sweep is

$$
\Delta\psi=3.68021705448911534.
$$

The true global sky coordinates are

$$
\theta_\infty=2.109420727694219,\qquad
\phi_\infty=\pi.
$$

The scratch reference returns the correct polar angle and $\phi_\infty=0$.

**Great-circle error: $2.06434385179$ rad.**

This also affects cardinal V4 samples. For example, the C1 upward ray at $\delta=0.01^\circ$ crosses three poles. Missing the final azimuth parity gives an angular error of approximately $2.32453$ rad.

**Fix:** Explicitly account for pole-crossing parity in the separated reference solution. For Schwarzschild, reconstruct the sky direction in the orbital plane,

$$
\mathbf n_\infty
=\cos\Delta\psi\,\hat{\mathbf r}_o+
\sin\Delta\psi\,\hat{\mathbf t}_o.
$$

Use a regular angular representation or coordinate patch for the renderer. Add upward and downward end-to-end Schwarzschild sky checks, including the existing V2 directions.

Exact axial *observation* can remain deferred. Exact meridional *propagation* is already necessary for M1's synthetic tests.

---

<a name="h4"></a>

## H4. Both available tail implementations contain mathematical defects

**References:** Plan lines 74, 235; Issues #3, lines 168–182; `offeq/tail_u.py:20–38,53–61`; `offeq/proto2.py:103–133`; `offeq-edge/floor_probe.py:14–19`; `floor_probe.txt:1–24`.

### Active $u$-continuation has an incorrect endpoint equation

Define

$$
u=\frac1r,\quad w=\frac{v}{r^2},\quad
B=a^2E^2-L_z^2-Q.
$$

In the prototype's backward Mino-time convention,

$$
\frac{du}{ds}=w,
$$

and the radial first integral becomes

$$
w^2=E^2+Bu^2+2MKu^3-a^2Qu^4.
$$

Differentiating gives the regular equation

$$
\boxed{\frac{dw}{ds}=Bu+3MKu^2-2a^2Qu^3.}
$$

Consequently,

$$
\left.\frac{dw}{ds}\right|_{u=0}=0.
$$

`tail_u.py:31–38` instead assigns $-2E^2$ at zero. Away from zero it subtracts two individually divergent quantities, creating avoidable cancellation and sensitivity to integration-stage placement.

I reproduced this on C3 `results_C3.json`, index 161, with `rtol=1e-12`, `atol=1e-10`.

| Tail calculation | Sky error |
|---|---:|
| Existing equation | $2.3132\times10^{-8}$ |
| Replacing only the $w'$ equation | $2.4041\times10^{-11}$ |

The original continuation reached $u\approx0$ with $w=-0.97854$, despite the required asymptotic value $w=-E\approx-0.979796$.

### Alternative quadrature tail advances in the wrong direction

`proto2.py:131–133` uses the physical sign of $p_\theta$ and adds the azimuthal contribution. Both must be reversed during backward continuation.

The corrected expressions are

$$
\operatorname{sgn}(\dot\theta_{\rm back})
=-\operatorname{sgn}(p_\theta),
\qquad
\phi_\infty=\phi_0-\Phi_r-L_zS.
$$

The approximately $0.0137$-rad errors in `floor_probe.txt:1–4` are explained by doubling the leading retrograde tail,

$$
2|\xi|/1000 \simeq 0.0137.
$$

**Fix:** Replace the singular radial expression with the polynomial above, correct both quadrature signs, require successful termination at $u=0$, and check $w\to-E$. Add a dedicated tail-only regression comparing multiple handoff radii against an independent complete solution.

Merely specifying the $u=1/r$ substitution will not correct these two implementations.

---

<a name="h5"></a>

## H5. V3's ordinary-ray sample currently excludes a legitimate worst-case failure in the narrative

**References:** Plan §5.3, line 225; Overview lines 626–637; `offeq/driver.py:42–46,85–103`; `offeq/results_C9.json:1`, zero-based indices 51 and 82.

The Overview discounts C9's worst random ray because it is only $0.17^\circ$ outside the edge. V3 explicitly includes rays at least $0.1^\circ$ outside.

I independently calculated both distance conventions for index 51.

- Radial observer-angle separation was $0.1659372^\circ$.
- Minimum great-circle separation from the critical curve was $0.1656360^\circ$.

It qualifies under either convention. At the proposed validation settings, the existing prototype gives $1.379\times10^{-7}$ rad.

The nearby actual 512² C9 pixel $(219,243)$ is $0.14608^\circ$ from the curve and produces $1.614\times10^{-7}$ rad.

**Fix:** Freeze inclusion criteria before calculating errors. Retain these as deterministic V3 regressions. Generate actual integer pixel indices for the pixel sample, as the current `rng.uniform` generates continuous directions. Report synthetic directions separately.

---

# Medium

<a name="m1"></a>

## M1. The inclined critical-curve extents are numerically inaccurate

**References:** Plan §3, lines 133–146; §5.3, lines 227, 239–252; Issues #1, line 27; #6, line 373.

The critical-curve equations are correct. The quoted C6, C7 and C9 horizontal endpoints are inconsistent with them.

I solved for the endpoints from

$$
\Theta_o(\tilde r)=
\eta(\tilde r)+a^2\cos^2\theta_o
-\xi(\tilde r)^2\cot^2\theta_o=0
$$

and evaluated the existing finite-observer projection at 50-digit working precision.

Values below retain the plan's photon-direction convention.

| Case | Plan horizontal extent | Recomputed extent |
|---|---|---|
| C6 | −7.3799° to +3.5138° | **−7.38106891° to +3.51405381°** |
| C7 | −5.6994° to +5.3244° | **−5.72421324° to +5.32781726°** |
| C9 | −6.7348° to +4.7751° | **−6.73577937° to +4.77595281°** |

C7's negative endpoint is wrong by approximately $4.33\times10^{-4}$ rad, over 4,300 times V5's error limit.

All configurations still fit comfortably inside their FOV.

**Fix:** Root-solve the admissibility endpoints. Restrict the photon shell to exterior, unstable orbits with $\Theta_o\ge0$, select the appropriate radial branch, and use both polar signs. Generate V5 expectations from continuous curve evaluations.

---

<a name="m2"></a>

## M2. The polar reference mishandles degenerate non-equatorial trajectories

**References:** Plan lines 78–80, 90, 232–234; Issues #3, lines 174–176; #6, lines 376–377; `offeq/ref.py:79–116,188–223`.

The reference distinguishes equatorial motion, ordinary motion and vortical motion. Two additional cases require explicit handling.

1. **Constant-latitude principal null rays.** The polar roots coincide. The implementation constructs a zero-length polar period and subsequently divides or takes a remainder by zero.
2. **Non-equatorial $\eta=0$ motion.** For $\xi^2<a^2$, the equator is a double polar root. An off-equatorial trajectory can approach it asymptotically. The ordinary periodic branch incorrectly permits equatorial crossing.

I reproduced a `ZeroDivisionError` on the outward principal-ray continuation at 30 and 40 digits. A non-equatorial $\eta=0$ example produced inconsistent results as precision changed.

**Fix:** Detect repeated polar roots separately. For constant latitude,

$$
\theta(s)=\theta_o,\qquad S=\frac{s}{\sin^2\theta_o}.
$$

Use a nonperiodic solution for the polar separatrix. Test both cases independently if escaped synthetic directions are expected to produce sky coordinates.

The previously established inward $\eta<0$ capture result remains valid.

---

<a name="m3"></a>

## M3. V2's angular evaluation can fail thousands of correct pixels

**References:** Plan lines 59, 93, 224; Issues #1, lines 34–35; #5, line 291; `offeq/sample.py:30–32`.

The prototype evaluates the observer angle using

$$
\alpha=\arccos\frac1{\sqrt{1+x^2+y^2}}.
$$

Near the optical axis, this loses significant digits. Reusing it for the V2 impact-parameter comparison introduces errors much larger than the $10^{-14}$ relative tolerance.

| Configuration | Resolution | Pixels exceeding $10^{-14}$ from this evaluation alone |
|---|---:|---:|
| C1 | 512² | 4,052 |
| C1 | 1024² | 15,720 |
| C2 | 512² | 412 |
| C2 | 1024² | 1,744 |

The maximum relative error for C1 at 1024² was approximately $1.16\times10^{-10}$.

**Fix:** Evaluate

$$
\rho=\operatorname{hypot}(x,y),\qquad
\alpha=\operatorname{atan2}(\rho,1),\qquad
\sin\alpha=\frac{\rho}{\operatorname{hypot}(1,\rho)}.
$$

Also assign a numerical absolute threshold to the radial $b/M=0$ assertion. The current acceptance criteria specify the measure without a bound.

---

<a name="m4"></a>

## M4. V12 does not require agreement between resolved ray classes

**References:** Plan lines 68–76, 234; Issues #3, lines 163–185; #5, line 302; `offeq/driver.py:86–103`.

V12 constrains unresolved counts and locations. It does not explicitly fail a resolved capture/escape disagreement against the independent reference.

The prototype calculates sky error only when **both** implementations report escape. A false capture silently removes that ray from the angular comparison.

A renderer could therefore report zero unresolved rays, omit incorrectly captured directions from V3 and still pass sampled edge checks away from the affected region.

**Fix:**

- Require exact class agreement on every independently classified validation ray outside the agreed ambiguity region.
- Require the expected number of eligible escaped rays to equal the number of successful angular comparisons.
- Fail missing, nonfinite or failed-tail results explicitly.
- Compare the full-resolution class mask against an independently projected critical curve.

This strengthens the resolved-class test independently of the already-open double-root policy.

---

<a name="m5"></a>

## M5. The nominal $10^{-14}$ runs were performed at a different effective tolerance

**References:** Overview lines 637, 650, 687–688; `offeq/driver.py:3`; `offeq-edge/run_edge.py:4,15`; `atol_probe.py:12–14`; installed `simulation-design/venv/lib/python3.13/site-packages/scipy/integrate/_ivp/common.py:44–51`.

The installed SciPy 1.18.1 clamps relative tolerances below

$$
100\epsilon_{\text{float64}}
=2.220446049250313\times10^{-14}.
$$

The prototype globally suppresses warnings.

Every requested `rtol=1e-14` experiment therefore used approximately $2.22\times10^{-14}$. The final step from $10^{-13}$ represented a factor of 4.50 in requested effective accuracy.

**Fix:** Record requested and effective tolerances, SciPy version, absolute tolerance vector, state variables and step counts. Remove blanket warning suppression. Relabel existing measurements before drawing convergence conclusions.

---

<a name="m6"></a>

## M6. The edge-difference analysis contains an underdetermined regression

**References:** `offeq-edge/diff_settings.py:16–28`; `diff_settings.md:2–21`.

The script constructs the close-fit sample using

```python
close = [d for d in ds if d <= 0.002]
```

C3 has only one qualifying offset, $0.001^\circ$.

It then fits a degree-one polynomial to that single point. This produces the spurious positive slopes $+0.42$ to $+0.80$ in the first C3 slope column.

The separate three-point C3 slope column is valid.

**Fix:** Require at least two distinct offsets for a linear slope, preferably three or more for a convergence test. Mark unsupported fits as unavailable and stop suppressing rank warnings.

---

<a name="m7"></a>

## M7. R4's tangential discrepancy originates in inconsistent launch constants

**References:** Plan lines 181, 206; Issues #2, lines 95, 103; `proto.py:42–48,60–68,83–93`; `offeq/ref.py:163–186`.

The original prototype generates $E,L_z$ in double precision and promotes them to mpmath before integrating the supposedly tangential reference trajectory.

For Schwarzschild at $r_o=50M$, the resulting constants leave

$$
R(r_o)=8.41235154\times10^{-10}
$$

instead of zero.

The leading missing endpoint contribution is

$$
\frac{2L_z\sqrt{R(r_o)}}{R'(r_o)}
\simeq1.2342151\times10^{-8}\ \text{rad}.
$$

I reproduced an actual discrepancy of $1.2342951\times10^{-8}$ rad.

This accounts for the previously unexplained tangential error.

**Fix:** Construct the exact tangential ray with $p_r=0$, enforce $R(r_o)=0$ algebraically, and factor the endpoint root before integration. Provide a reference interface accepting signed local directions, since a finite inward-facing pinhole coordinate cannot represent the $90^\circ$, $120^\circ$ or $170^\circ$ R1/R4 launches.

---

<a name="low-spec-ambiguities"></a>

# Low / Spec Ambiguities

| Finding | References | Concrete correction |
|---|---|---|
| **The printed horizon value cannot support its setup tolerance.** | Plan line 210; Issues #1, line 36 | The actual value is $1.43588989435406735522M$. The printed value differs by $4.07\times10^{-12}M$. Generate the expected value independently at high precision. |
| **The Bardeen limiting statement omits scaling and horizontal reversal.** | Plan lines 248–252 | Write $\alpha_B=\lim_{r_o\to\infty}(-r_on_{(\phi)})$, $\beta_B=\lim_{r_o\to\infty}r_on_{(\theta)}$. The direction cosines themselves approach zero. |
| **The tetrad orientation and vertical test remain underspecified.** | Plan lines 56–60, 224; Audit 2 line 79; Issues #1, lines 24, 35 | Choose positive $e_{(r)}^r,e_{(\theta)}^\theta,e_{(\phi)}^\phi$. For C1 up by 10°, assert $p_\theta/E=+8.861446459336184M$. The existing $\xi=0,b>0$ assertion is insensitive to vertical reversal. |
| **The sign-trap wording overstates time asymmetry.** | Plan line 60; Issues #1, line 25 | Kerr is invariant under simultaneous $t,\phi$ reversal. Launching the wrong future-directed ray still produces a geodesic in the original Kerr metric, whose spatial tracing corresponds to the reversed-spin calculation. Preserve the prescribed backward momentum convention. |
| **V6 uses prograde/retrograde terminology at zero spin.** | Plan lines 205, 228 | For C1/C2 test the two signed $\xi=\pm3\sqrt3M$ horizontal endpoints. Define prograde by $aL_z>0$ for nonzero spin, explicitly including C5. |
| **Relative errors remain undefined for zero-valued R3 targets.** | Plan line 205; Issues #2, line 102; #5, line 288 | If the shell test includes equatorial $\eta=0$ or polar $\xi=0$, use dimensionless absolute residuals for those components. |
| **The inward ray with an exterior radial turn needs an explicit transition.** | Plan lines 68–72; Issues #3, lines 163–166 | Specify that these M1 rays scatter at the accessible outer simple root and subsequently escape. Reserve unresolved for actual numerical failure. |
| **C0 needs an explicit Minkowski specialization.** | Plan lines 45, 116–120, 210, 223, 234 | Retain a fiducial length, set $M=a=0$ in the metric, use $r_o=50$ fiducial units, and require all C0 pixels to escape. Exclude horizon and critical-curve assertions. |
| **The checkerboard is insufficiently specified for reproducibility.** | Overview lines 12–17, 479–487; Plan lines 26, 196; Issues #1, lines 32–33; #5, line 312 | Fix $\phi_o$, global sky orientation, tile boundaries, seam and pole rules, label placement, sampling/filtering and output encoding. Compare class masks separately because a black checkerboard tile can conceal a false capture. |
| **The axial follow-up cannot directly reuse the displayed projection.** | Plan lines 248–252, 282; Issues #7, lines 416–423 | Use the axial limit with $\xi=0$, solve $r^3-3Mr^2+a^2(r+M)=0$ for the exterior photon orbit, and use $\sin\alpha_{\rm sh}=\sqrt{\Delta_o(\eta+a^2)}/(r_o^2+a^2)$. For the proposed configuration I obtain **5.5272884404°**. |
| **The proposed fast-path accuracy is sensitive to one-ULP differences.** | Plan line 283; Issues #8, line 451 | At C2 pixel $(478,360)$, 1024², changing $b$ by one double-precision ULP changes the exact endpoint by $2.06\times10^{-10}$ rad. Define whether #8 demands arithmetic reproducibility or independently validated physical accuracy. A uniform $10^{-12}$ comparison may reject sound implementations. |
| **The symbolic inequality checks need explicit domains.** | Plan line 215; Issues #6, line 378; #9, lines 473–483 | State assumptions on $M,r,E,\theta,a$, admissible constants, and nonzero denominators. Distinguish polynomial identity checks from positivity proofs and test both against the implemented functions. |
| **The runtime estimate omits the second final-resolution comparison.** | Plan lines 157–163, 196; Issues #5, line 312; #8, line 444 | At the original nominal cost, a second complete 1024² pass adds about 35 core-hours, or at least 7 for C3/C4 alone. Rebenchmark the actual validation configuration. |
| **The dependency graph is incomplete.** | Plan lines 11–16; Issues #2, line 108; #3, lines 172, 185–188 | #3 requires #2 for borderline adjudication. #1's final render acceptance also requires #3. Separate camera/integrator completion from final render acceptance. |

I found no additional independent physics defect in the closed coordinate decision in #4 or the parked scope of #9.

---

# Bonus Diagnostic on Open Items

<a name="bonus-1"></a>

## 1. C4's unexplained error is a mixed-precision turning-point defect in `ref.py`

**This is the most consequential diagnostic from the review.**

**References:** `offeq/ref.py:15–18,50–61,163–186,253–259`; `offeq-edge/run_edge.py:20–26,69–75`; `analysis_extra.md:42–55`; `atol_probe.txt:1–24`.

### Root cause

`reference_sky` first calls

```python
c = pixel_to_constants(a, ro, tho, x, y)
cls, rturn = classify(a, ro, c)
```

`pixel_to_constants` converts its local arguments into mpmath numbers. The caller's `a` remains a Python float.

Inside `classify`, this expression consequently contains a binary64 multiplication.

```python
A = a*a*E - a*L
```

The radial quadrature subsequently receives `mp.mpf(a)` and squares it in multiprecision.

For the actual float representing 0.9,

$$
\operatorname{mpf}(a_{\rm float}^2)
-\operatorname{mpf}(a_{\rm float})^2
=1.3322676295501878\times10^{-17}.
$$

The classifier and quadrature therefore use slightly different radial polynomials. The turning point found by the former is not a zero of the latter.

At a simple turning point, an endpoint residual $\epsilon_R>0$ produces a leading two-leg Mino-time error of magnitude

$$
\frac{4\sqrt{\epsilon_R}}{R'(r_t)}.
$$

This converts a floating-point-level polynomial discrepancy into an angular error around $10^{-8}$ or larger.

Increasing mpmath precision from 40 to 60 digits preserves the original float multiplication. That explains the apparently perfect reference convergence.

### Direct numerical evidence

For C4, $\psi=0^\circ,\delta=0.1^\circ$, `results_edge.jsonl:76`:

| Quantity | Value |
|---|---:|
| Turning-radius discrepancy | $9.837\times10^{-18}M$ |
| Residual in the quadrature's $R(r_t)$ | $1.341\times10^{-16}$ |
| Predicted reference azimuth bias | $-1.66234\times10^{-8}$ rad |
| Measured reference azimuth bias | $-1.66234\times10^{-8}$ rad |
| Saved reference $\phi_\infty$ | 6.817127802179242 |
| Independently recomputed $\phi_\infty$ | 6.817127818802675 |

Casting the spin consistently before classification alone brought this equatorial reference into agreement with the independently factored calculation to approximately $2.5\times10^{-20}$ rad at 40 digits.

Other examples:

| C4 ray | Saved reference bias magnitude |
|---|---:|
| $\psi=0^\circ,\delta=0.01^\circ$ | $5.7642\times10^{-8}$ |
| $\psi=0^\circ,\delta=0.001^\circ$ | $1.8727\times10^{-7}$ |
| $\psi=180^\circ,\delta=0.1^\circ$ | $1.1583\times10^{-7}$ |
| $\psi=180^\circ,\delta=0.001^\circ$ | $1.5874\times10^{-6}$ |

Across the saved edge data, **174 of 208 C4 reference directions and 41 of 80 C3 reference directions** differed from my independently evaluated directions by more than $10^{-8}$ rad.

### Concrete fix

1. Convert every input once, at the entry to the reference solver and under the intended working precision.
2. Use the same converted constants for the tetrad, polynomial, roots and quadrature.
3. Factor the turning root explicitly. With $r_t$ the root,

$$
R(r_t+s^2)
=s^2\left[
R'(r_t)+\frac{R''(r_t)}2s^2+
\frac{R'''(r_t)}6s^4+E^2s^6
\right].
$$

The square-root substitution can then cancel $s$ analytically.

4. Reject unexplained complex contributions. `ref.py:259` currently discards imaginary parts unconditionally through `mp.re`.
5. Compare precision-convergence results before converting them to binary64.

The existing C4 tables and reference-derived slopes should be regenerated.

---

<a name="bonus-2"></a>

## 2. V4's original absolute angular bound appears attainable

**References:** Plan lines 226, 271; Overview lines 681–688; `offeq-edge/analysis.md:17–38,80–101`; `summary.md:8–11`.

After correcting the reference calculation, I recomputed the slopes of the original prototype's absolute error against the three planned offsets.

| Configuration | Corrected log-log slope range |
|---|---:|
| C3 | −1.114 to −1.004 |
| C4 | −1.037 to −1.004 |

C4's anomalous slopes disappear. The supplementary $0.0002^\circ$–$0.002^\circ$ C4 slopes also fall between approximately −1.015 and −0.993.

More importantly, I ran the full planned 64-angle, three-offset experiment using the canonical Hamiltonian path with `rtol=1e-13`, `atol=1e-14`, plus regular continuation to infinity.

### Maximum great-circle error by configuration

| Case | $0.1^\circ$ | $0.01^\circ$ | $0.001^\circ$ |
|---|---:|---:|---:|
| C1 | 1.39e−12 | 1.35e−11 | 1.42e−10 |
| C2 | 1.08e−11 | 1.10e−10 | 1.09e−9 |
| C3 | 2.56e−12 | 2.24e−11 | 4.00e−10 |
| C4 | 5.92e−12 | 6.20e−11 | 5.88e−10 |
| C5 | 2.56e−12 | 2.24e−11 | 4.00e−10 |
| C6 | 5.59e−12 | 2.67e−11 | 2.77e−10 |
| C7 | 1.85e−10 | 5.54e−10 | 9.90e−10 |
| C8 | 9.55e−12 | 2.01e−11 | 1.95e−10 |
| C9 | 1.94e−12 | 1.67e−11 | 2.04e−10 |
| **Original V4 bound** | **1e−8** | **1e−7** | **1e−6** |

All 1,728 angular comparisons passed the original absolute bound.

The maximum Hamiltonian residual was $9.26\times10^{-11}$, in C7. The maximum relative $K$ drift was $3.88\times10^{-11}$.

There is a separate problem with the mandatory tenfold per-ray improvement. At fixed `atol=1e-14`, 36 of the 1,728 directions missed this ratio when tightening `rtol` from $10^{-10}$ to $10^{-12}$, despite excellent absolute accuracy.

For example, C3 at $\psi=191.25^\circ,\delta=0.01^\circ$ improved from $1.39\times10^{-11}$ to $7.55\times10^{-12}$ rad. Both results already outperform the absolute requirement by four orders of magnitude.

**Recommendation:** Keep V4's original absolute angular bound provisionally. Recalibrate the convergence requirement using an aggregate statistic and an independently justified error floor. The evidence for loosening the absolute bound was collected using a materially different integrator and a biased reference.

---

<a name="bonus-3"></a>

## 3. C7's near-pole breakdown is strongly associated with evolving $\mu=\cos\theta$

**References:** `offeq/proto2.py:51–73`; `offeq/results_C7.json:1`, indices 396, 398, 404, 412 and 419; Overview lines 652–661.

The worst saved C7 ray is index 404.

$$
\xi=-9.02925261\times10^{-5},\qquad
\eta=238.4999310.
$$

It reaches approximately

$$
\sin\theta_{\min}=5.84\times10^{-6}.
$$

The prototype calculates $\sin^2\theta=1-\mu^2$, which at that point is only approximately $3.41\times10^{-11}$. The polar acceleration then contains $L_z^2\mu/\sin^3\theta$.

A small absolute error in $\mu$ becomes a large relative error in the polar force. The hard floor at `proto2.py:53` also permits invalid angular states to produce enormous or nonfinite forces.

### Controlled experiment

I retained the original radial Mino-time formulation and replaced the angular state $\mu$ with $\theta$, using `sin(theta)` directly.

| Index 404 setting | Original $\mu$ error | Direct-$\theta$ error |
|---|---:|---:|
| `rtol=1e-12`, `atol=1e-10` | $1.223\times10^{-2}$ | $8.81\times10^{-11}$ |
| `rtol=1e-12`, `atol=1e-14` | $4.280\times10^{-2}$ | $1.34\times10^{-11}$ |

Across all 38 escaped stress directions, the canonical direct-$\theta$ implementation at `rtol=1e-13`, `atol=1e-14` achieved a maximum sky error of $2.73\times10^{-12}$ rad.

### C4 requires pole protection too

The actual C4 pixel grid contains directions closer to the pole than the worst saved C7 synthetic ray.

| C4 resolution and pixel | $|\xi|$ | Approximate minimum $\sin\theta$ |
|---|---:|---:|
| 512², $(250,24)$ | $3.015\times10^{-5}$ | $3.186\times10^{-6}$ |
| 1024², $(503,207)$ | $1.716\times10^{-5}$ | $2.126\times10^{-6}$ |

Both escape. Their radial image-angle offsets from the shadow are approximately $31.58^\circ$ and $20.03^\circ$.

The original $\mu$ formulation had already accumulated relative $K$ errors exceeding $10^{-5}$ within 5,000 accepted steps on these rays.

Direct $\theta$ substantially improves matters, but the reflected southern C4 rays can still exhibit severe cancellation near $\theta=\pi$. On the reflected 512² example I measured relative $K$ drift of $6.42\times10^{-9}$ even at `atol=1e-14`.

**Recommendation:** Use a regular angular patch for both poles in M1. A local colatitude measured from the nearer pole is a minimal option. I also tested a Cartesian unit-direction and angular-momentum representation with regular inverse-radius dynamics, obtaining angular errors below $4\times10^{-13}$ on all 38 C7 stress rays and the tested C4 pole cases. That alternative requires its own implementation and validation.

---

<a name="bonus-4"></a>

## 4. V12's current spatial condition effectively requires zero unresolved development pixels

**References:** Plan lines 152, 234, 274; Issues #3, lines 179–185; #5, line 302.

I evaluated the complete pixel-centre masks using two independent approaches.

- Classification from the exterior minimum of the radial potential.
- Classification against the finite-distance projected photon shell, with Schwarzschild's analytic circle for C1 and C2.

The resulting masks agreed at every tested pixel.

### Predicted geometric capture counts

These are useful deterministic regression targets for the specified pinhole camera.

| Configuration | 512² captured | 1024² captured |
|---|---:|---:|
| C0 | 0 | 0 |
| C1 | 6,456 | 25,904 |
| C2 | 18,916 | 75,640 |
| C3 | 6,080 | 24,346 |
| C4 | 18,662 | 74,646 |
| C5 | 6,080 | 24,346 |
| C6 | 6,002 | 24,010 |
| C7 | 5,788 | 23,160 |
| C8 | 6,372 | 25,512 |
| C9 | 6,350 | 25,416 |

At 512², the closest pixel centre in any black-hole configuration is C8 pixel $(307,242)$, approximately $1.078\times10^{-6}$ rad from the analytic curve.

Consequently, **no 512² pixel centre qualifies for V12's $10^{-6}$-rad unresolved allowance**.

At 1024², I found 16 qualifying C2 pixels and two C8 pixels. The other configurations had none.

This also shows why the unresolved-fraction criterion alone is misleading for these resolutions. The spatial condition dominates it.

**Recommendation:** Use these geometric masks as independent classification fixtures, explicitly document the effective zero-unresolved requirement at development resolution, and keep the numerical ambiguity policy separate from the pixel-centre geometry.

---

**Bottom line:** The evidence supports proceeding with a canonical BL Hamiltonian renderer, a tighter explicitly calibrated absolute tolerance, regular angular propagation, and a corrected independent reference. The current measurements do not establish a need to relax the scientific angular thresholds. The reference solver and the end-to-end verification gaps should be addressed first.
---

<a name="resolution"></a>

## Resolution

Adopted by Nate on 2026-12-17 and written into [Kerr Milestone 1 Plan](Kerr-Milestone-1-Plan), [Milestone 1](https://github.com/AllHailSeizure/simularity-astar/milestone/1), and issues #1, #2, #3, #5, #6, #7 and #8:

1. **Canonical BL Hamiltonian renderer (H1, H2):** keep the plan's canonical BL Hamiltonian with covariant momenta. Note that the scratch off-equator prototype integrated $v = \Delta p_r$ in Mino time with $r'' = R'/2$, so its calibration numbers do not carry over. Fix photon normalisation at $-p \cdot u_o = 1$.
2. **Validation tolerances and timing (H2, M5):** set validation sample candidates to `rtol = 1e-13` and `atol = 1e-14`, calibrated on the canonical renderer. Record requested and effective tolerances (SciPy clamps `rtol` below $100\varepsilon \approx 2.22 \times 10^{-14}$), SciPy version, `atol` vector and step counts; remove blanket warning suppression. Keep final-render settings judged by the pixel-count test (zero differing pixels away from the shadow edge, at most 1% of shadow-edge pixels, about 6 on C3 and 13 on C4 at $1024^2$), with candidate values recalibrated on the canonical renderer. Include a timing run of `atol = 1e-14` covering both $1024^2$ passes (primary and comparison) and note that the nominal runtime estimate omits the second $1024^2$ pass (about +35 core-hours nominal).
3. **Reference solver fixes (C1, H3, M2, M7, Bonus 1):** convert every input once at entry at working precision and reuse the same constants throughout; factor the turning root; reject unexplained imaginary parts; compare precision convergence before converting to binary64. Add **R5** (complete Kerr lens-map fixtures for C3, C5, C4, C6, C7 and C9, regenerated at higher precision by a mathematically distinct implementation), so R1–R4 becomes R1–R5 everywhere. Handle the $\phi \to \phi + \pi$ jump on exact meridional pole crossings and add upward/downward Schwarzschild sky checks (including C1 up 10°: $\theta_\infty = 2.109420727694219$, $\phi_\infty = \pi$). Detect repeated polar roots (constant-latitude principal null rays use $\theta = \theta_o$, $S = s/\sin^2\theta_o$; non-equatorial $\eta = 0$ separatrix uses a non-periodic solution). Construct the exact tangential R4 ray with $p_r = 0$ and $R(r_o) = 0$ algebraically through an interface accepting signed local directions. Use high-precision $r_+ = 1.43588989435406735522\,M$ for $a_* = 0.9$, and dimensionless absolute residuals for zero-valued R3 components.
4. **Tail to infinity (H4):** use the regular $u = 1/r$ continuation with $dw/ds = Bu + 3MKu^2 - 2a^2Qu^3$, requiring termination at $u = 0$ with $w \to -E$. In the quadrature version, reverse the $\theta$-motion sign and use $\phi_\infty = \phi_0 - \Phi_r - L_z S$. Add a tail-only regression across several handoff radii.
5. **Poles in both renderer and reference (H3, Bonus 3, Perturabo item 1):** measure colatitude from the nearer pole ($\theta$ in the north, $\pi - \theta$ in the south) and handle $\phi \to \phi + \pi$ explicitly on pole crossings, or use a fully regular angular representation. Applies to C4 as well as C7. Exact meridional propagation is now in M1; the exact on-axis observer view stays in F1 (#7).
6. **Validation-test fixes (H5, M1, M3, M4, Bonus 2, Bonus 4, Perturabo items 2–3):**
   - **V2:** compute $\alpha$ with $\rho = \operatorname{hypot}(x, y)$, $\alpha = \operatorname{atan2}(\rho, 1)$, $\sin\alpha = \rho/\operatorname{hypot}(1, \rho)$; bound the radial $b/M$ check at $\le 10^{-14}$.
   - **V3:** freeze inclusion criteria before computing errors; keep the C9 outliers (index 51 at $0.16564^\circ$ and $512^2$ pixel $(219, 243)$) as deterministic regressions; sample actual integer pixel indices and report synthetic directions separately.
   - **V4:** retain the original absolute bound $10^{-8}\text{ rad} \times (0.1^\circ/\delta)$ and the $10\times$ per-ray shrink rule, exempting a ray whose tighter-setting error is already below $1/100$ of its V4 bound (fixed before recalibration).
   - **V5:** update the C6, C7 and C9 horizontal extents to the root-solved values (C6 $-7.38106891^\circ$ to $+3.51405381^\circ$, C7 $-5.72421324^\circ$ to $+5.32781726^\circ$, C9 $-6.73577937^\circ$ to $+4.77595281^\circ$), root-solve endpoints, and generate V5 expectations from continuous curve evaluations. Update the stale $n_{(\theta)}$ note (Perturabo verified it to $3 \times 10^{-41}$).
   - **V6:** use signed $\xi = \pm 3\sqrt{3}\,M$ endpoints at zero spin and define prograde by $a L_z > 0$.
   - **V10/V11:** store and test the full V11 contraction $\lvert g^{\mu\nu}p_\mu p_\nu\rvert/E^2$ with a consistent factor of 2.
   - **V12:** require exact capture/escape class agreement with the reference on every independently classified validation ray; require eligible escaped ray count to equal successful angle comparisons; fail missing, non-finite or failed-tail results; compare the full class mask against the independently projected critical curve using the geometric capture counts as fixtures; drop the non-increasing unresolved-count rule; keep the $10^{-6}$-rad spatial rule (noting it admits 0 pixels at $512^2$ across C0–C9, and 16 in C2 and 2 in C8 at $1024^2$); specify that inward rays with an exterior turn scatter at the outer simple root and escape, reserving unresolved for real numerical failure. Remove stale `1e-12` wording from V4 and V12.
7. **Other spec clarifications (Low table):** fix the Bardeen limit scaling and horizontal sign; fix tetrad orientation ($e_{(r)}^r, e_{(\theta)}^\theta, e_{(\phi)}^\phi > 0$) and C1 up $10^\circ$ check $p_\theta/E = +8.861446459336184\,M$; tighten sign-trap wording ($t,\phi$ simultaneous reversal); specify C0 Minkowski specialisation; specify checkerboard reproducibility parameters and separate class-mask comparison; state domains for SymPy checks; update the dependency graph (#3 needs #2 for borderline cases; #1 final render acceptance needs #3); note one-ULP sensitivity and open reproducibility-vs-accuracy decision on #8.
