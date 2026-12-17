# Audit 1 (Perturabo, 2026-12-16)

[Wiki home](Home) · [Audits](Audits) · [Kerr Simulation Overview](Kerr-Simulation-Overview) · [Kerr Milestone 1 Plan](Kerr-Milestone-1-Plan) · [Milestone 1](https://github.com/AllHailSeizure/simularity-astar/milestone/1)

I've read the [Kerr planning discussion](Kerr-Simulation-Overview) and checked its physics. The [summary at the top of the page](Kerr-Simulation-Overview#what-the-discussion-settled) is sound, but the [original replies](Kerr-Simulation-Overview#original-discussion) underneath leave three gaps that could change the first milestone's results. The main repo has no files at all (an empty clone), so this critique is based only on the wiki page.

**What the project and plan are**

Nate wants a scientifically accurate simulation of a rotating (Kerr) black hole that you can eventually fly into, through the outer horizon. The plan agreed in [exchange 3](Kerr-Simulation-Overview#phase-1--pure-spacetime-geometry) is to start by rendering how the black hole warps a checkerboard painted on the distant sky, tracing light paths backwards from each camera pixel. Stars, frequency shifts and human vision come later, and live piloting was [set aside](Kerr-Simulation-Overview#we-could-still-make-it-interactive) in favour of prerendering views along fixed paths.

**Ranked critique**

1. **The observer in the first experiment is never defined.**

   [Observer, camera and configurations, issue #1](https://github.com/AllHailSeizure/simularity-astar/issues/1)

   <a name="item-1-observer"></a>The [summary's comparison table](Kerr-Simulation-Overview#how-the-first-experiment-would-work) only says "A static observer sees a circular shadow" (zero spin).
   - *Why it matters:* the picture depends on how the observer moves, not just where they are. A camera fixed relative to distant stars, a zero-angular-momentum observer and a freely falling observer all see different images from the same spot, because of aberration. Near the horizon, and inside the ergosphere where no static observer can exist, this becomes a large difference.
   - *What to do instead:* [define each comparison fully](Kerr-Milestone-1-Plan#observer-and-camera-every-configuration): spacetime, spin, observer distance, inclination, observer four-velocity (suggest a static observer far out) and the camera's orientation and field of view. On the axis, "stays circular" is true for the outline, but the whole lensed image, not just the grid, shows the rotation. The wording invites misreading.

2. **The validation list mixes checks that test nothing.**

   [Independent reference solver, issue #2](https://github.com/AllHailSeizure/simularity-astar/issues/2) · [Renderer validation suite, issue #6](https://github.com/AllHailSeizure/simularity-astar/issues/6)

   <a name="item-2-validation-checks"></a>In exchange 3 the ["analytical results" table](Kerr-Simulation-Overview#scientific-validation) includes the Schwarzschild horizon (2GM/c²), the photon sphere (3GM/c²) and the Kerr horizon.
   - *Why it matters:* the first is a formula the renderer never measures. The horizon radius only shows that coordinates are set up correctly, not that light paths are right. None of these tests can fail because of a bug in the tracing.
   - *What to do instead:* use tests that have known answers and actually fail when the tracing is wrong:
     - Build an [independent reference solver](Kerr-Milestone-1-Plan#independent-reference-solver). Kerr light paths separate, so each can be reduced to elliptic integrals. In Schwarzschild that is exact: the deflection of a light ray is a closed-form elliptic integral.
     - Compute the Kerr shadow outline analytically (the [Bardeen critical curve](Kerr-Milestone-1-Plan#critical-curve)) in closed form and compare it, not pixel counts, with the rendered edge.
     - Fit the lensed images of point markers to the known series of higher-order images (their brightness falls in a ratio of e^(−π) per half-turn, for Schwarzschild).
     > **Correction (2026-12-16):** The brightness claim in the bullet above was not verified as written. What was verified, for Schwarzschild, is that near the critical curve a ray's impact-parameter offset from the critical value, |b − b_c|, shrinks by a factor e^(−π) for each extra half-turn (an additional azimuthal angle π) around the black hole. Checking the magnification now: in the same limit, the magnification of a small source, and therefore the received flux and the solid angle of its lensed image, scales the same way, by e^(−π) per extra half-turn. This does not apply to surface brightness, which gravitational lensing conserves (specific intensity I_ν/ν³ is invariant). It is also not the ratio between consecutive higher-order images of a point marker. For a source at infinity whose direction is offset by an angle β from the optical axis, consecutive images on opposite sides of the hole are separated alternately by azimuthal angles 2β and 2π − 2β, so the ratio of their offsets, and of their fluxes, approaches e^(−2β) and e^(−(2π − 2β)) respectively. Only the product over two consecutive images approaches e^(−2π). Numerical check (Schwarzschild, source and observer at infinity): for β = 0.05, 0.3 and 1.0 rad, the consecutive-image flux ratios converge to 0.904837, 0.548812 and 0.135335, matching e^(−2β), and the alternating ratios match e^(−(2π − 2β)); each pair multiplies to e^(−2π) ≈ 0.00186744.
     - Test at a [finite camera distance](Kerr-Milestone-1-Plan#observer-projection), not just from infinity. There the Schwarzschild critical impact parameter 3√3 r_g doesn't directly give the shadow size seen by the observer; it has to be converted to an angle in the observer's own frame. The [summary flags this](Kerr-Simulation-Overview#proposed-checks-before-adding-realism), but the table doesn't.

3. **Unresolved rays have no rule for being told apart from captured ones.**

   [Ray classification, issue #3](https://github.com/AllHailSeizure/simularity-astar/issues/3)

   <a name="item-3-unresolved-rays"></a>The summary correctly flags the risk that integration failures could "artificially enlarge" the shadow, and says the [thresholds "remain open"](Kerr-Simulation-Overview#proposed-checks-before-adding-realism). But it doesn't say how to classify a ray.
   - *Why it matters:* just outside the shadow edge, rays loop around the black hole many times before escaping. Loose step counts or tolerances turn those escaping rays into captured ones, which moves the edge, exactly the failure named.
   - *What to do instead:* [set the rule in advance](Kerr-Milestone-1-Plan#ray-classification-from-the-radial-equation):
     - A ray counts as captured only if it crosses the outer horizon.
     - It counts as escaped only if it reaches the distant reference sphere with the radius increasing.
     - Anything else, including a ray that uses up its step budget, gets the diagnostic colour.
     - Log how many rays fall in each class as tolerances tighten, and require that share to shrink toward zero.
     - Use the independent reference solver from item 2 to decide the borderline pixels.

4. **Kerr–Schild coordinates, and double precision as the "reference", are proposed before they're needed.**

   [Boyer–Lindquist and higher-precision reference, issue #4](https://github.com/AllHailSeizure/simularity-astar/issues/4) (closed, merged into #1 and #2) · [Observer, camera and coordinates, issue #1](https://github.com/AllHailSeizure/simularity-astar/issues/1) · [Independent reference solver, issue #2](https://github.com/AllHailSeizure/simularity-astar/issues/2)

   <a name="item-4-coordinates-and-precision"></a>[Exchange 3](Kerr-Simulation-Overview#mathematical-foundation) and the [summary](Kerr-Simulation-Overview#proposed-checks-before-adding-realism) propose "horizon-penetrating Kerr–Schild coordinates" and "double precision" for the reference implementation.
   - *Why it matters:* horizon-crossing is step 7. For the first milestone the camera is outside, so Boyer–Lindquist coordinates are fine and their conserved quantities are simpler to write down and check. Kerr–Schild can be added when horizon crossing is built.
   - Double precision is usually enough. But near the critical curve, even a small error in a ray's starting direction moves where it ends up by an amount that grows exponentially with the number of loops. For the higher-order images near the edge, double precision can be the limit, not the integrator.
   - *What to do instead:* start in [Boyer–Lindquist](Kerr-Milestone-1-Plan#coordinates-units-and-integration) and switch to (or add) Kerr–Schild at the horizon-crossing step. Compute the reference images at higher precision, or with the elliptic-integral solver, so ordinary double precision has something to be checked against.

5. **Some numbers that look like pass criteria never get pinned down.**

   [Pass thresholds, issue #5](https://github.com/AllHailSeizure/simularity-astar/issues/5) · [Renderer validation suite, issue #6](https://github.com/AllHailSeizure/simularity-astar/issues/6)

   <a name="item-5-thresholds"></a>The table names "increased numerical precision" with "convergence towards the same result", and mentions "monitor… drift" in the conserved quantities, but gives no thresholds.
   - *Why it matters:* "converges" can't pass or fail without a tolerance and a rule for when to stop tightening.
   - *What to do instead:* before coding, write down the [tolerances](Kerr-Milestone-1-Plan#5-verification-plan-and-pass-thresholds), for example:
     - the maximum angular error in the sky direction against the reference solver;
     - the maximum error in the shadow edge;
     - the allowed drift in energy, angular momentum, Carter constant and the null condition.
   - The [summary](Kerr-Simulation-Overview#proposed-checks-before-adding-realism) does say "thresholds remain open", so this is a gap to fill, not an error.

6. **Where the other LLM agreed too easily or padded.** <a name="item-6-exchange-1"></a>
   - In [exchange 1](Kerr-Simulation-Overview#1-the-black-hole-itself), Nate asked what else would be ignored. The reply was an encyclopaedia: a BH "translational velocity" parameter, damage modes, jets, MHD, polarization. It also said "My inclination would be to support all four [ambitions]" and marked eight phenomena "Essential" or "High" before any goal was fixed.
   - It didn't ask what hardware or time budget Nate has. Piloting was Nate's own [suggestion to drop](Kerr-Simulation-Overview#we-could-still-make-it-interactive).
   - It never raised the observer-frame or classification gaps above.
   - The good parts came after Nate pushed back in [exchange 3](Kerr-Simulation-Overview#phase-1--pure-spacetime-geometry). So the first reply's scope was driven by the model's enthusiasm, not by his goal.

**Physics claims I checked**

Most are correct:
- The redshift formula g = (−k·u)_obs / (−k·u)_em, and bolometric brightness scaling as g⁴.
- Horizon, photon sphere and critical impact parameter values, and the Kerr horizon r₊ = r_g(1+√(1−a*²)).
- The shadow staying circular when viewed along the spin axis.
- The claim that a falling observer sees light from infinity redshifted to half at the horizon: I recomputed it and it holds, since the observed frequency is ω_∞/(1+√(2M/r)).
- The GM/c³ timescales, roughly 49 µs, 4.9 ms, 21 s and 8.9 h.
- That the black hole has no glowing surface to Doppler-shift.
- That the inner horizon is physically uncertain because of mass inflation.

The one mistake I found is small. [Exchange 1](Kerr-Simulation-Overview#1-the-black-hole-itself) lists "translational velocity" as a black hole parameter. In an asymptotically flat spacetime the black hole can always be taken at rest, so the motion belongs to the sources and the observer. The later summary corrects this itself.

**What's solid and should be left alone**

- Using Kerr, with Schwarzschild as the zero-spin case and flat spacetime as a control.
- Nate's decision to validate geometry on a checkerboard first, with numbered squares, before realism.
- Tracing backwards from each camera pixel, and the local observer frame (tetrad).
- Checking that reversed spin mirrors the image.
- Keeping diagnostic colours for unresolved rays.
- Building Schwarzschild before Kerr.
- Keeping the first phase monochromatic.
- The [pixel inspector](Kerr-Simulation-Overview#one-feature-id-particularly-like-to-include), as an optional debugging tool.
- Distinguishing the horizon, the photon sphere and the shadow.
- Prerendering 360° views along fixed paths instead of live flight.

The later steps, 6–10 in the [development order](Kerr-Simulation-Overview#proposed-development-order), are fine as a rough list and don't need planning yet.
