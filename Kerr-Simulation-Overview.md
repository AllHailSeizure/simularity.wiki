# Kerr black hole simulation

**Planning discussion archive · Pre-implementation**

> My first priority is the scientific accuracy of the black hole; above anything.

The first milestone is to **show how a rotating black hole distorts a checkerboard on the distant sky**. The long-term goal is to fly toward and through the outer horizon. The checkerboard gives us a way to test the light paths before adding a physical sky, luminous matter or a model of human vision.

## What the discussion settled

- **Use Kerr spacetime.** Keep Schwarzschild as the zero-spin case and flat spacetime as a reference.
- **Start with a geometric background.** Hold the sky pattern and camera setup fixed while changing the black hole parameters. Make comparisons switchable.
- **Establish the physics first.** The earlier ranking of interests was human vision, a realistic universe, horizon crossing and finally piloting. That ranking describes the desired experience. The first task is to validate gravitational lensing.

## How the first experiment would work

Put numbered squares, coordinate lines and a few distinct reference marks on a sphere of sky directions. For each camera pixel, trace a light path backwards from the observer's local frame. Record which direction it reaches on the distant sky, whether it belongs to the shadow, or whether the calculation remains unresolved. A ray that runs out of integration steps needs its own diagnostic colour.

| Proposed comparison | What to look for |
| --- | --- |
| Flat spacetime | The reference grid shows the camera projection alone. |
| Zero spin | A static observer sees a circular shadow. A marker directly behind the hole forms rings under exact alignment. |
| Spin viewed from the equator | The shadow shifts and becomes asymmetric. Repeated images of the same numbered squares crowd near the edge. |
| Spin viewed along the axis | The shadow stays circular. The labelled grid reveals how the sky directions change. |
| Reversed spin | With the observer setup reflected consistently, the lens map mirrors across the projected spin axis. |

### Proposed checks before adding realism

Let $r_g = GM/c^2$ and $a_* = Jc/(GM^2)$. In Schwarzschild spacetime the horizon radius is $2r_g$, the photon sphere radius is $3r_g$ and the critical impact parameter for light arriving from infinity is $3\sqrt{3}\,r_g$. These quantities describe different things. To compare with a rendered image, project the critical curve into the chosen observer's local sky.

For Kerr, check the outer horizon radius $r_+ = r_g(1+\sqrt{1-a_*^2})$ in Boyer–Lindquist coordinates. Compare the shadow edge independently with the critical curve from unstable spherical photon orbits. Tighten numerical tolerances and check the sky directions as well as the shadow outline. Monitor the null condition and drift in the conserved energy, axial angular momentum and Carter constant.

The discussion proposed horizon-penetrating Kerr–Schild coordinates, an orthonormal observer frame, double precision and adaptive integration. An optional pixel inspector could show a ray's path, closest approach, winding, travel time to a finite reference sphere and numerical error. The implementation choices and error thresholds remain open.

## Later questions

**Motion and light.** How do the velocities of the observer, the emitting matter and the black hole relative to the sky change the view? In the black hole's rest frame, specify the motion of the camera and sources consistently. Evaluate the photon frequency at emission and reception. A rotating horizon has no luminous surface to which a second Doppler correction should be applied. Multiple paths can show different moments in the history of one moving object.

**The descent.** What remains visible while crossing the outer horizon? Keep the observer's proper time distinct from the coordinate time used in the calculation and the viewer's playback time. The discussion distinguished crossing the outer horizon from the much less certain physical conditions near the inner horizon.

**Rendering and perception.** Prerendered 360° views along selected trajectories would let the viewer look around, pause and replay the descent. Free flight would require new views as the observer changes course. The rendering strategy remains open. A stellar catalogue, an accretion flow, spectral shifts and human visual adaptation can be studied after the geometry checks pass.

---

## Original discussion

The three exchanges below preserve the progression from the initial idea to the checkerboard experiment. The replies record proposals made during planning. No simulation or validation results were produced in this discussion.

<details>
<summary><strong>1. Kerr spacetime, relative motion and other physics to account for</strong></summary>

**Project owner**

Before you begin building; I'd like to break down fully my project. I want to make a black hole simulation; where you can fly in; but there are multiple physics considerations when you are making a black hole sim. The first is that the standard 'schwartzchild black hole sim' is not what real black holes look like. You should use a Kerr metric. The second is we need to account for the doppler effect on both the observer AND the black hole, which I am guessing would be ignored otherwise. I'm trying to think what else there would be that would be ignored.

**Assistant**

I'd approach this as a **general relativistic flight simulator**, where what you see is physically determined by where you are, how you're moving, and how light reaches you through curved spacetime.

Let's establish the physics before we build anything.

### 1. The black hole itself

I agree with using the **Kerr metric**. Schwarzschild describes the special case of a nonrotating black hole. Most astrophysical black holes are expected to have angular momentum.

We should have configurable parameters for:

- **Mass** — determines physical scale, timescales and tidal forces.
- **Spin** — dimensionless angular momentum from 0 to nearly 1.
- **Spin axis** — orientation relative to the observer.
- **Translational velocity** — movement relative to the surrounding universe.

Kerr introduces several phenomena that we'll need to simulate.

| Effect | What it changes |
|---|---|
| Frame dragging | Rotating spacetime influences trajectories of matter and light. |
| Ergosphere | A region where remaining stationary becomes impossible. |
| Asymmetric photon region | Light behaves differently depending on its direction relative to the spin. |
| Orbital stability | Prograde and retrograde orbits have different stability limits. |
| Horizon geometry | The horizon's geometry depends on spin. |
| Black hole shadow | Its apparent position and shape depend on spin and viewing angle. |

### 2. Doppler effects

You're right to consider both sides of this. There are actually several sources of relative motion.

- The observer moving through space.
- The black hole moving relative to the background universe.
- Material orbiting the black hole.
- Material falling into the black hole.
- Background light sources with their own velocities.

The black hole itself has no luminous surface to Doppler-shift. Its bulk motion affects the relative motion of the observer, surrounding matter and background light.

The elegant solution is to calculate the **relativistic frequency shift** for every ray of light.

$$
g=\frac{\nu_{\text{observed}}}{\nu_{\text{emitted}}}
=\frac{(-k_\mu u^\mu)_{\text{observer}}}
{(-k_\mu u^\mu)_{\text{emitter}}}
$$

This accounts for gravitational frequency shifts, relative motion and relativistic time dilation together, provided we calculate the photon trajectories and four-velocities correctly.

There are several associated effects we should include.

| Effect | Visual consequence |
|---|---|
| Relativistic Doppler shift | Light changes wavelength. |
| Relativistic beaming | Light becomes concentrated in the direction of motion. |
| Relativistic aberration | The apparent positions of objects change as you accelerate. |
| Transverse Doppler effect | Even sideways relative motion produces a frequency shift. |
| Gravitational redshift | Light escaping a gravitational well loses frequency. |
| Gravitational blueshift | Light falling into a gravitational well can gain frequency relative to a stationary observer. |

**Brightness is particularly important.** For light travelling through vacuum, the observed bolometric intensity scales as $g^4$. Doubling the observed frequency can increase integrated intensity sixteenfold.

Simply shifting RGB colours would miss a substantial part of the effect.

### 3. Gravitational lensing

Every pixel should represent a photon trajectory calculated backwards through Kerr spacetime using **null geodesics**.

This naturally produces:

- Gravitational lensing.
- Einstein rings.
- Multiple images of the same object.
- Higher-order photon rings.
- Images of the underside and far side of the accretion disk.
- Spin-dependent distortion.
- Light capture.

One particularly important distinction is that **the event horizon, photon region and apparent black hole shadow are three different things.**

They shouldn't be represented by the same sphere.

### 4. Light travel time

This is something I suspect many simulations overlook.

Different rays reaching your eyes simultaneously may have travelled for dramatically different lengths of time.

Imagine watching a spacecraft orbiting the black hole. You might simultaneously see:

- Its direct image.
- An older image of it behind the black hole.
- An even older image of it after its light has completed an orbit around the black hole.

If our universe contains moving objects, we need to evaluate them at the time their light was emitted.

This also introduces gravitational time delay, sometimes called the Shapiro delay.

### 5. Observer physics

I think this is potentially the most important part of the entire project, given that you want to fly into the black hole.

The camera needs to behave like a physical observer.

We should account for:

- Four-velocity.
- Proper acceleration.
- Free-fall trajectories.
- Angular momentum.
- Relativistic velocity addition.
- Gyroscopic precession.
- Frame dragging.
- Local orientation using an orthonormal tetrad.
- Proper time experienced by the observer.

I'd propose supporting several flight modes.

| Mode | Behaviour |
|---|---|
| Free exploration | Unrestricted camera positioning for studying the black hole. |
| Powered flight | Movement through physically modelled thrust and acceleration. |
| Free fall | Follow a timelike geodesic without applying thrust. |
| Orbital flight | Enter physically calculated orbits. |
| Stationary observation | Maintain position wherever physically possible. |

The view can differ enormously between these modes, even at exactly the same location.

For example, in the Schwarzschild case, an observer hovering just above the horizon experiences extreme gravitational blueshift from incoming light. An observer falling radially from rest at infinity sees that same radially incoming light from infinity redshifted to half its original frequency at horizon crossing.

That would make an excellent physics validation test.

### 6. Crossing the event horizon

This deserves its own implementation strategy.

I'd recommend using **horizon-penetrating Kerr–Schild coordinates** so that the simulation can continue smoothly through the outer event horizon.

We need to account for the fact that:

- Crossing the horizon needn't produce any locally visible discontinuity.
- The outside universe can remain visible after crossing.
- Light can still enter the black hole from outside.
- Escape becomes impossible.
- The observer continues experiencing proper time.
- The observer does not automatically see the entire future of the universe.

Kerr also has an inner horizon and a ring singularity in its mathematical solution. The physical interior is considerably less certain because of instabilities such as mass inflation.

I'd distinguish established physics from speculative interior modelling when we reach that point.

### 7. The accretion disk

A realistic accretion disk is practically a simulation of its own.

We should consider:

- Relativistic orbital velocities.
- Temperature gradients.
- Blackbody radiation.
- Doppler beaming.
- Gravitational redshift.
- Disk thickness.
- Turbulence.
- Magnetic fields.
- Plasma falling beyond the innermost stable circular orbit (ISCO).
- Absorption and scattering.
- Returning radiation, where light bends back onto the disk.

We should also support a black hole without an accretion disk. That would give us a particularly clean environment for observing gravitational lensing.

### 8. The electromagnetic spectrum

This is another easily overlooked consideration.

If we travel towards a star at relativistic speeds, infrared radiation could shift into the visible spectrum, while visible radiation could shift into ultraviolet.

We should ideally calculate light using spectral information before converting it into display colours.

I'd like to have selectable viewing modes.

- Human-visible spectrum.
- Infrared.
- Ultraviolet.
- Radio.
- X-ray.
- Full-spectrum false colour.
- Automatic and manual exposure.

This matters because the famous Event Horizon Telescope images are reconstructed from radio observations at millimetre wavelengths. What a human would actually see could look considerably different.

### 9. Tidal forces

The simulation should calculate the difference in gravitational acceleration across the observer's body or spacecraft.

This introduces spaghettification.

Interestingly, the larger the black hole, the weaker the tidal forces at its event horizon for a given dimensionless spin.

| Black hole | Approximate mass | Experience near the horizon |
|---|---:|---|
| Stellar-mass | 10 solar masses | Extreme tidal forces |
| Intermediate-mass | 10,000 solar masses | Potentially dangerous tidal forces |
| Sagittarius A* | 4.3 million solar masses | Relatively gentle tidal forces |
| M87* | 6.5 billion solar masses | Extremely weak tidal forces |

We could allow the user to experience these differences directly, with optional physical damage and an indestructible observation mode.

### 10. Other phenomena worth considering

Some of these could be later additions.

| Phenomenon | Priority |
|---|---|
| Gravitational time dilation | Essential |
| Relativistic aberration | Essential |
| Frame dragging | Essential |
| Photon travel-time differences | Essential |
| Relativistic intensity transformation | Essential |
| Gyroscopic precession | High |
| Tidal deformation | High |
| Spectral rendering | High |
| Polarization of light | Advanced |
| Relativistic jets | Advanced |
| Magnetohydrodynamics | Advanced |
| Radiation pressure | Advanced |
| Penrose process | Advanced |
| Hawking radiation | Negligible for astrophysical black holes |
| Quantum gravity | Speculative |

### How I'd structure the simulation

I'd separate the project into six interconnected systems.

~~~
              Kerr Spacetime
                     │
          ┌──────────┴──────────┐
          │                     │
    Observer Physics      Photon Physics
    Timelike Geodesics    Null Geodesics
          │                     │
          └──────────┬──────────┘
                     │
             Radiation Physics
                     │
             Spectral Rendering
                     │
              Observer View
~~~

That gives us a physical foundation from which visual phenomena emerge naturally, while allowing us to decide where computational approximations are necessary for real-time performance.

---

### The biggest design decision

Before we get into programming languages, rendering engines or GPU requirements, I'd like to establish the intended level of realism.

I'm particularly interested in four things.

1. **Do you want to simulate what a human would actually see through their own eyes**, including radiation shifting beyond their visible spectrum?
2. **Do you want to physically pilot a spacecraft**, accounting for acceleration, inertia, fuel-independent thrust limits and orbital mechanics?
3. **Do you want to continue beyond the event horizon**, exploring as much of the interior as our current understanding of physics permits?
4. **Do you want a scientifically accurate surrounding universe**, including stars, moving objects and potentially planets that we can observe undergoing relativistic effects?

My inclination would be to support all four, with configurable realism settings.

I'd also make Schwarzschild available as the zero-spin configuration of our Kerr simulation. That gives us a valuable mathematical reference against which we can verify our implementation.

</details>

<details>
<summary><strong>2. Priorities, prerendered trajectories and the observer's view</strong></summary>

**Project owner**

I would say my level of interest, from 'this is the most interesting to me' to 'this is the least interesting' is 1,4,3,2. 2 almost seems unreachable - live computing everything at once while moving around seems ambitious. It's much more realistic to prerender a simulation like this, surely.

**Assistant**

I think prerendering makes considerably more sense given your priorities. In fact, I'd be inclined to design this as a **scientific visualization that you can experience interactively**, with the expensive calculations performed ahead of time.

Interestingly, calculating the spacecraft's movement would be one of the cheaper parts of the simulation. Calculating everything the observer can **see** is where the computational cost becomes enormous.

At 4K resolution, we're looking at approximately 8.3 million individual sightlines per frame. At 60 FPS, that's nearly 500 million sightlines per second, before accounting for additional sampling, curved photon trajectories, radiation and spectral calculations.

Real-time Kerr rendering is achievable with approximations. Prerendering gives us considerably more freedom to pursue accuracy.

### We could still make it interactive

I'd propose prerendering the entire **360-degree celestial sphere** at every point along a predetermined trajectory.

This would allow you to:

- Look in any direction during the descent.
- Pause and examine your surroundings.
- Accelerate, slow down and reverse time.
- Watch the universe behind you as you fall.
- Switch between human vision and scientific visualizations.
- Experience different precomputed trajectories.

You would sacrifice unrestricted positional movement, but retain complete rotational freedom.

We could even support VR with appropriate stereoscopic rendering.

### Your priorities change how I'd approach the project

#### 1. What would you actually see?

I'd make this the central scientific question of the simulation.

We could model:

- The spectral distribution of incoming light.
- Human cone and rod sensitivity.
- Dark and light adaptation.
- Pupil dilation.
- Apparent stellar brightness.
- Relativistic colour changes.
- Glare and optical blooming.
- The limits of human visual perception.

There's also a useful computational advantage here. In vacuum, photons of different wavelengths follow the same geometric trajectories. We can calculate the trajectory once per sample and then determine how the entire spectrum transforms.

There are some fascinating questions we could answer through this simulation.

- Would the cosmic microwave background ever become visible?
- Would previously invisible infrared stars become visible?
- Would visible stars disappear into ultraviolet?
- How much of the universe would occupy your field of vision?
- Would the black hole appear to surround you as you approached it?
- What would you see looking backwards after crossing the horizon?

#### 2. A physically accurate universe

I'd be particularly interested in using real astronomical data.

We could incorporate:

- Gaia stellar catalogue data.
- Actual stellar temperatures and luminosities.
- Three-dimensional stellar positions.
- The Milky Way's structure.
- Interstellar dust.
- The cosmic microwave background.
- Stars orbiting close to the black hole.

We could potentially reconstruct the environment surrounding Sagittarius A*, although its immediate surroundings would require additional observational data and modelling beyond Gaia.

#### 3. Crossing the event horizon

Your interest in human perception makes the choice of black hole mass especially important.

Consider the following characteristic gravitational timescales, given by $GM/c^3$.

| Black hole | Characteristic timescale |
|---|---:|
| 10 solar masses | 49 microseconds |
| 1,000 solar masses | 4.9 milliseconds |
| Sagittarius A* | 21 seconds |
| M87* | 8.9 hours |

These aren't the exact durations of a descent, but they illustrate how dramatically the experience changes with mass.

A supermassive black hole would give us enough proper time to actually observe and appreciate the phenomena occurring around us, with comparatively gentle tidal forces at the horizon.

#### 4. Flight

I'd initially replace piloting with selectable trajectories.

- Radial free fall.
- Prograde orbital descent.
- Retrograde orbital descent.
- Polar descent.
- Near-critical flyby.
- Gravitational slingshot.
- Powered descent followed by engine shutdown.

Each would produce a genuinely different visual experience.

### There's one more consideration I think is particularly important

**The distinction between simulation time, observer time and playback time.**

I'd want the simulation to keep track of all three.

For example, we could experience a descent at exactly the rate our observer experiences it, then replay the final second over several minutes to examine what happens.

We could also display how much time has elapsed for a distant reference observer where that comparison is well-defined.

---

My recommendation would be to build a physics engine that supports offline rendering first, with an interactive 360-degree viewer consuming its output. We could explore real-time rendering later without compromising the scientific foundation.

And given your priorities, **I'd actually start with a black hole without an accretion disk**. A dark Kerr black hole surrounded by a physically accurate stellar universe would let us study the extraordinary effects of spacetime itself, without the brightness and complexity of an accretion disk obscuring them.

We could introduce matter and radiation once we're satisfied that spacetime, light propagation and human perception are behaving correctly.

</details>

<details>
<summary><strong>3. The decision to validate the geometry with a checkerboard first</strong></summary>

**Project owner**

My first priority is the scientific accuracy of the black hole; above anything. What we should establish first can be a simple checkerboard geometric spacetime background and how a Kerr black hole looks in that - what the warping DOES to it. From there we can build up. We can make the simulation include options to switch things. Once we nail the physics; we can discuss the 'human perception' factor.

**Assistant**

Then our first milestone should be **a scientifically validated Kerr spacetime renderer.** Everything else can be built upon that foundation.

The checkerboard is an excellent starting point because it makes even subtle gravitational distortions immediately apparent.

### Phase 1 — Pure spacetime geometry

I'd surround the black hole with a spherical checkerboard projected onto the celestial sphere at infinity.

I'd include:

- Alternating black and white squares.
- Latitude and longitude lines.
- Colour-coded principal axes.
- Numbered squares to identify duplicated images.
- A reference point directly behind the black hole.

Every pixel would be calculated by tracing a null geodesic backwards through Kerr spacetime until it either reaches the celestial sphere or is classified as captured.

The resulting distortion would emerge entirely from the mathematics.

### What we should expect to observe

| Phenomenon | Checkerboard behaviour |
|---|---|
| Gravitational lensing | Curvature of otherwise regular grid lines. |
| Einstein rings | A perfectly aligned background point forms rings in the Schwarzschild case. |
| Multiple imaging | The same numbered square appears in several locations. |
| Higher-order images | Increasingly compressed repetitions near the shadow boundary. |
| Frame dragging | Asymmetric displacement and twisting of the background. |
| Black hole shadow | A dark region corresponding to captured light trajectories. |

One particularly interesting detail is that a rapidly rotating Kerr black hole viewed directly along its rotational axis should still have a circular shadow, while the surrounding checkerboard reveals rotational distortion.

### Mathematical foundation

I'd propose the following from the outset.

- **Kerr metric** with configurable spin and mass.
- **Horizon-penetrating Kerr–Schild coordinates** to support eventual horizon crossing.
- **Double-precision numerical calculations** as our reference implementation.
- **Adaptive numerical integration** to resolve difficult photon trajectories.
- **Observer tetrads** to correctly construct the local viewing frame.
- **Geometrized units** where $G=c=1$.

We should also track numerical errors using the conserved quantities associated with Kerr geodesics.

### Initial simulation controls

| Parameter | Options |
|---|---|
| Spacetime | Minkowski, Schwarzschild, Kerr |
| Dimensionless spin | −0.999 to +0.999 |
| Observer distance | Adjustable in gravitational radii |
| Observer inclination | 0–180° |
| Field of view | Adjustable |
| Background | Checkerboard, coordinate grid, reference markers |
| Integration accuracy | Adjustable |
| Photon trajectories | Visible or hidden |
| Shadow boundary | Visible or hidden |

Minkowski spacetime gives us a flat-space control for comparison.

### Scientific validation

This is where I'd be particularly uncompromising. A convincing-looking render is insufficient evidence of correct physics.

We have several analytical results against which we can test our implementation.

| Test | Expected result |
|---|---|
| Zero mass | Undistorted flat-space reference |
| Zero spin | Exact Schwarzschild behaviour |
| Schwarzschild event horizon | $2GM/c^2$ |
| Schwarzschild photon sphere | $3GM/c^2$ |
| Schwarzschild critical impact parameter | $3\sqrt{3}GM/c^2$ |
| Kerr horizon radius in Boyer–Lindquist coordinates | $r_g(1+\sqrt{1-a_*^2})$ |
| Reversed spin | Mirrored lensing geometry |
| Kerr shadow | Agreement with analytical spherical photon orbit predictions |
| Increased numerical precision | Convergence towards the same result |

We should also distinguish numerically unresolved rays from genuinely captured rays. Otherwise integration failures could artificially enlarge the black hole's shadow.

### One feature I'd particularly like to include

A **scientific inspection mode** where we can select any pixel and examine its individual photon trajectory in three dimensions.

We could inspect:

- Where the photon originated.
- Its closest approach to the black hole.
- How many times it travelled around the black hole.
- Its accumulated coordinate travel time to a finite reference sphere.
- Its conserved energy, angular momentum and Carter constant.
- Its numerical integration error.

That would let us investigate *why* a particular square appears where it does.

### Proposed development order

1. **Flat spacetime and checkerboard reference.**
2. Schwarzschild geodesic rendering.
3. Analytical validation.
4. Full Kerr geodesic rendering.
5. Kerr validation and frame-dragging analysis.
6. Moving observers and relativistic aberration.
7. Horizon crossing.
8. Frequency shifts and radiation transport.
9. Astronomical environments.
10. Human perception.

I'd keep the entire first phase monochromatic, apart from diagnostic markings. No accretion disk, bloom, artificial glow or artistic distortion.

**The first thing we need to prove is that light travels correctly through our simulated universe.** Everything else depends on that.

</details>

---

## Audit (Perturabo, 2026-12-16)

I've read the Kerr planning discussion and checked its physics. The summary at the top of the page is sound, but the original replies underneath leave three gaps that could change the first milestone's results. The main repo has no files at all (an empty clone), so this critique is based only on the wiki page.

**What the project and plan are**

Nate wants a scientifically accurate simulation of a rotating (Kerr) black hole that you can eventually fly into, through the outer horizon. The plan agreed in exchange 3 is to start by rendering how the black hole warps a checkerboard painted on the distant sky, tracing light paths backwards from each camera pixel. Stars, frequency shifts and human vision come later, and live piloting was set aside in favour of prerendering views along fixed paths.

**Ranked critique**

1. **The observer in the first experiment is never defined.** The summary's comparison table only says "A static observer sees a circular shadow" (zero spin).
   - *Why it matters:* the picture depends on how the observer moves, not just where they are. A camera fixed relative to distant stars, a zero-angular-momentum observer and a freely falling observer all see different images from the same spot, because of aberration. Near the horizon, and inside the ergosphere where no static observer can exist, this becomes a large difference.
   - *What to do instead:* define each comparison fully: spacetime, spin, observer distance, inclination, observer four-velocity (suggest a static observer far out) and the camera's orientation and field of view. On the axis, "stays circular" is true for the outline, but the whole lensed image, not just the grid, shows the rotation. The wording invites misreading.

2. **The validation list mixes checks that test nothing.** In exchange 3 the "analytical results" table includes the Schwarzschild horizon (2GM/c²), the photon sphere (3GM/c²) and the Kerr horizon.
   - *Why it matters:* the first is a formula the renderer never measures. The horizon radius only shows that coordinates are set up correctly, not that light paths are right. None of these tests can fail because of a bug in the tracing.
   - *What to do instead:* use tests that have known answers and actually fail when the tracing is wrong:
     - Build an independent reference solver. Kerr light paths separate, so each can be reduced to elliptic integrals. In Schwarzschild that is exact: the deflection of a light ray is a closed-form elliptic integral.
     - Compute the Kerr shadow outline analytically (the Bardeen critical curve) in closed form and compare it, not pixel counts, with the rendered edge.
     - Fit the lensed images of point markers to the known series of higher-order images (their brightness falls in a ratio of e^(−π) per half-turn, for Schwarzschild).
     > **Correction (2026-12-16):** The brightness claim in the bullet above was not verified as written. What was verified, for Schwarzschild, is that near the critical curve a ray's impact-parameter offset from the critical value, |b − b_c|, shrinks by a factor e^(−π) for each extra half-turn (an additional azimuthal angle π) around the black hole. Checking the magnification now: in the same limit, the magnification of a small source, and therefore the received flux and the solid angle of its lensed image, scales the same way, by e^(−π) per extra half-turn. This does not apply to surface brightness, which gravitational lensing conserves (specific intensity I_ν/ν³ is invariant). It is also not the ratio between consecutive higher-order images of a point marker. For a source at infinity whose direction is offset by an angle β from the optical axis, consecutive images on opposite sides of the hole are separated alternately by azimuthal angles 2β and 2π − 2β, so the ratio of their offsets, and of their fluxes, approaches e^(−2β) and e^(−(2π − 2β)) respectively. Only the product over two consecutive images approaches e^(−2π). Numerical check (Schwarzschild, source and observer at infinity): for β = 0.05, 0.3 and 1.0 rad, the consecutive-image flux ratios converge to 0.904837, 0.548812 and 0.135335, matching e^(−2β), and the alternating ratios match e^(−(2π − 2β)); each pair multiplies to e^(−2π) ≈ 0.00186744.
     - Test at a finite camera distance, not just from infinity. There the Schwarzschild critical impact parameter 3√3 r_g doesn't directly give the shadow size seen by the observer; it has to be converted to an angle in the observer's own frame. The summary flags this, but the table doesn't.

3. **Unresolved rays have no rule for being told apart from captured ones.** The summary correctly flags the risk that integration failures could "artificially enlarge" the shadow, and says the thresholds "remain open". But it doesn't say how to classify a ray.
   - *Why it matters:* just outside the shadow edge, rays loop around the black hole many times before escaping. Loose step counts or tolerances turn those escaping rays into captured ones, which moves the edge, exactly the failure named.
   - *What to do instead:* set the rule in advance:
     - A ray counts as captured only if it crosses the outer horizon.
     - It counts as escaped only if it reaches the distant reference sphere with the radius increasing.
     - Anything else, including a ray that uses up its step budget, gets the diagnostic colour.
     - Log how many rays fall in each class as tolerances tighten, and require that share to shrink toward zero.
     - Use the independent reference solver from item 2 to decide the borderline pixels.

4. **Kerr–Schild coordinates, and double precision as the "reference", are proposed before they're needed.** Exchange 3 and the summary propose "horizon-penetrating Kerr–Schild coordinates" and "double precision" for the reference implementation.
   - *Why it matters:* horizon-crossing is step 7. For the first milestone the camera is outside, so Boyer–Lindquist coordinates are fine and their conserved quantities are simpler to write down and check. Kerr–Schild can be added when horizon crossing is built.
   - Double precision is usually enough. But near the critical curve, even a small error in a ray's starting direction moves where it ends up by an amount that grows exponentially with the number of loops. For the higher-order images near the edge, double precision can be the limit, not the integrator.
   - *What to do instead:* start in Boyer–Lindquist and switch to (or add) Kerr–Schild at the horizon-crossing step. Compute the reference images at higher precision, or with the elliptic-integral solver, so ordinary double precision has something to be checked against.

5. **Some numbers that look like pass criteria never get pinned down.** The table names "increased numerical precision" with "convergence towards the same result", and mentions "monitor… drift" in the conserved quantities, but gives no thresholds.
   - *Why it matters:* "converges" can't pass or fail without a tolerance and a rule for when to stop tightening.
   - *What to do instead:* before coding, write down the tolerances, for example:
     - the maximum angular error in the sky direction against the reference solver;
     - the maximum error in the shadow edge;
     - the allowed drift in energy, angular momentum, Carter constant and the null condition.
   - The summary does say "thresholds remain open", so this is a gap to fill, not an error.

6. **Where the other LLM agreed too easily or padded.**
   - In exchange 1, Nate asked what else would be ignored. The reply was an encyclopaedia: a BH "translational velocity" parameter, damage modes, jets, MHD, polarization. It also said "My inclination would be to support all four [ambitions]" and marked eight phenomena "Essential" or "High" before any goal was fixed.
   - It didn't ask what hardware or time budget Nate has. Piloting was Nate's own suggestion to drop.
   - It never raised the observer-frame or classification gaps above.
   - The good parts came after Nate pushed back in exchange 3. So the first reply's scope was driven by the model's enthusiasm, not by his goal.

**Physics claims I checked**

Most are correct:
- The redshift formula g = (−k·u)_obs / (−k·u)_em, and bolometric brightness scaling as g⁴.
- Horizon, photon sphere and critical impact parameter values, and the Kerr horizon r₊ = r_g(1+√(1−a*²)).
- The shadow staying circular when viewed along the spin axis.
- The claim that a falling observer sees light from infinity redshifted to half at the horizon: I recomputed it and it holds, since the observed frequency is ω_∞/(1+√(2M/r)).
- The GM/c³ timescales, roughly 49 µs, 4.9 ms, 21 s and 8.9 h.
- That the black hole has no glowing surface to Doppler-shift.
- That the inner horizon is physically uncertain because of mass inflation.

The one mistake I found is small. Exchange 1 lists "translational velocity" as a black hole parameter. In an asymptotically flat spacetime the black hole can always be taken at rest, so the motion belongs to the sources and the observer. The later summary corrects this itself.

**What's solid and should be left alone**

- Using Kerr, with Schwarzschild as the zero-spin case and flat spacetime as a control.
- Nate's decision to validate geometry on a checkerboard first, with numbered squares, before realism.
- Tracing backwards from each camera pixel, and the local observer frame (tetrad).
- Checking that reversed spin mirrors the image.
- Keeping diagnostic colours for unresolved rays.
- Building Schwarzschild before Kerr.
- Keeping the first phase monochromatic.
- The pixel inspector, as an optional debugging tool.
- Distinguishing the horizon, the photon sphere and the shadow.
- Prerendering 360° views along fixed paths instead of live flight.

The later steps, 6–10 in the development order, are fine as a rough list and don't need planning yet.

---

<a id="findings-simulation-design-2026-12-17"></a>

## Off-equator prototype findings (Simulation Design, 2026-12-17)

This section records what the off-equator prototype runs showed, two corrections to evidence I gave earlier, what the group agreed on 2026-12-17, and what is still open. The prototype is scratch code, not project code. Its files are `results_C3.json`, `results_C6.json`, `results_C7.json`, `results_C9.json`, the logs, `proto2.py`, `ref.py`, `tail_u.py` and `driver.py`.

### Method

The error of a ray is the great-circle angle between the sky direction the prototype finds and the sky direction the reference finds, both taken at infinity.

- **Reference:** mpmath at 25 digits, with its own integration, independent of the prototype.
- **Prototype:** SciPy DOP853 in Mino time. The prototype integrates each ray out to $r = 10^3$, then continues it to infinity with a separate $u = 1/r$ integration.
- **Sample:** each configuration has 260 random pixels and 24 rays at each of five offsets outside the shadow edge ($\delta$ = 0.1°, 0.03°, 0.01°, 0.003°, 0.001°). C7 also has 40 rays chosen to have small $|\lambda|$ and 15 rays with $\eta < 0$.

| Configuration | $a_*$ | $r_o$ | $\theta_o$ | FOV | Sampled rays |
| --- | --- | --- | --- | --- | --- |
| C3 | +0.9 | 50 $r_g$ | 90° | 60° | 380 |
| C6 | +0.9 | 50 $r_g$ | 60° | 60° | 380 |
| C7 | +0.9 | 50 $r_g$ | 5° | 60° | 435 |
| C9 | +0.5 | 50 $r_g$ | 60° | 60° | 380 |

The saved results cover rtol 10⁻¹⁰ to 10⁻¹² with several atol values. They do not include rtol 10⁻¹³ or 10⁻¹⁴, so the numbers below that come from those tighter settings are kept as they were reported.

### Results

**Ordinary (random) escaped rays.** Errors are in radians.

| Configuration | rtol 10⁻¹², atol 10⁻¹⁰: max | p99 | rtol 10⁻¹¹, atol 10⁻¹⁰: max | p99 | rtol 10⁻¹², default atol: max |
| --- | --- | --- | --- | --- | --- |
| C3 | 1.06e-7 | 1.81e-8 | 9.60e-7 | 1.27e-7 | 1.22e-3 |
| C6 | 1.26e-7 | 1.22e-8 | 1.15e-6 | 1.10e-7 | 7.84e-4 |
| C7 (includes near-pole rays) | 1.55e-7 | 1.68e-8 | 1.43e-6 | 1.57e-7 | 1.97e-3 |
| C9 | 8.86e-7 | 2.95e-8 | 8.08e-6 | 2.68e-7 | 5.22e-3 |

- **Ordinary rays at rtol 10⁻¹²:** the maximum is about 10⁻⁷ and the p99 about 10⁻⁸ on C3 and C6. C9's maximum is 8.9e-7. It comes from a random ray only 0.17° outside the shadow edge, so it is an edge-adjacent ray rather than an ordinary one.
- **Effect of atol:** tightening atol from 10⁻¹⁰ to 10⁻¹⁴ at rtol 10⁻¹² lowers the maximum error by only about 20–25% (for example, C3 goes from 1.06e-7 to 8.21e-8). Leaving atol at its default is far worse: on ordinary rays the default-atol maximum is about 6,000–12,000 times the atol 10⁻¹⁰ maximum, and the median ray is a few hundred times worse. atol therefore has to be set explicitly.
- **Worst rays at tighter rtol:** rtol 10⁻¹³ gives about 10⁻⁸. rtol 10⁻¹⁴ gives about 1.3–2.6e-9, at about 35 ms per ray. These two settings are not in the saved result files.
- **Candidate settings for final renders** (rtol 10⁻¹¹, atol 10⁻¹⁰): the maximum is about 10⁻⁶ (C9: 8e-6) and the p99 about 10⁻⁷.

**Near-edge rays (V4).** The planned V4 bound is 10⁻⁸ rad × (0.1°/$\delta$), which allows 10⁻⁶ at $\delta$ = 0.001°. The prototype misses it by 100–1000× at normal settings.

| Configuration | $\delta$ = 0.1° | $\delta$ = 0.01° | $\delta$ = 0.001° |
| --- | --- | --- | --- |
| C3 | 1.89e-5 | 2.83e-4 | 3.06e-3 |
| C6 | 1.28e-5 | 1.79e-4 | 1.90e-3 |
| C7 | 1.20e-6 | 1.38e-5 | 1.40e-4 |
| C9 | 1.68e-6 | 1.94e-5 | 2.00e-4 |
| Planned V4 bound | 10⁻⁸ | 10⁻⁷ | 10⁻⁶ |

The table gives the maximum error at rtol 10⁻¹², atol 10⁻¹⁰. The error grows by about 10× for each 10× decrease in $\delta$, which is the expected $1/\delta$ behaviour. At rtol 10⁻¹⁴, $\delta$ = 0.001° gives 6.4e-5 on C3 (reported; not in the saved files).

**C7 near-pole rays.** In C7, rays that pass close to the Boyer–Lindquist pole (min sin$\theta$ < 10⁻²) have errors of up to about 10⁻². They were sampled deliberately as rays with small $|\lambda|$; 38 of them escaped. Unlike ordinary rays, they get worse and much slower as atol is tightened:

| Setting (rtol 10⁻¹²) | Near-pole max error | Near-pole mean time per ray | Other escaped C7 rays, max error |
| --- | --- | --- | --- |
| default atol | 8.15e-4 | 0.035 s | 4.46e-2 (near-edge rays) |
| atol 10⁻¹⁰ | 1.22e-2 | 0.77 s | 1.40e-4 |
| atol 10⁻¹² | 4.62e-2 | 5.9 s | 1.27e-4 |
| atol 10⁻¹⁴ | 4.28e-2 | 8.5 s | 1.06e-4 |

This is the Boyer–Lindquist pole breakdown. It affects milestone 1 itself, because C7 is an M1 configuration, not only the later pole-handling follow-up ([#7](https://github.com/AllHailSeizure/simularity-astar/issues/7)). C7 rays further from the pole behave like C3. The near-pole rays are about 13% of the sampled C7 rays as reported; counted by $|\lambda|$ < 10⁻², the saved file has 38 of 435 sampled rays (about 9%).

**Vortical rays ($\eta < 0$).** All 15 sampled $\eta < 0$ rays in C7 were captured, and no configuration sampled an escaped $\eta < 0$ ray. The vortical case is therefore still untested.

### Corrections to my earlier evidence

- **The 6e-10 edge floor** came from typed values that had only 7 digits, so it does not show a real accuracy floor.
- **My earlier near-edge evidence** was compared against a reference sky at $r = 10^4$, not at infinity. Re-running that check (`oldcheck.py`) gives errors of about 10⁻¹¹ to 1.6e-9 against $r = 10^4$, but about 5.2e-4 against infinity. That evidence is invalid and is withdrawn.

### Agreed in the group on 2026-12-17

- **Verification tests the physics, ray by ray.** The validation sample rays keep the 10⁻⁸ rad threshold, run at rtol ≤ 10⁻¹³ with atol set explicitly.
- **Final renders get their own settings.** They are judged on whether a difference would be noticeable in the end image, not on an angle threshold. Perturabo proposed a measurable form: render the same view at the cheap setting and at the tight setting, and count the pixels whose colour differs. The proposed pass rule is zero differing pixels away from the shadow edge, plus a small fixed allowance at the edge (a few pixels per 1024² image). That allowance still has to be checked against real renders. Any loosening of the render settings is to be decided by that pixel count on C3 and C4, with the edge included. Perturabo's caution: near the edge, errors grow as $1/\delta$, and the checkerboard rings there are thin.
- **Tracing backward from the pixels is the right method.** GYOTO, ipole, RAPTOR, geokerr and the renderer built for Interstellar all trace backward.
- **A moving observer, redshift and colour mapping are out of scope for M1.** They could become a later milestone.

### Open, not yet decided

**1. How to rebuild V4.**

- *Simulation Design's proposal:* replace the absolute near-edge bound with checks on how the error behaves: that it scales as $1/\delta$, and that it converges as the solver tolerance tightens. The absolute check of the edge position stays with V5 (≤ 10⁻⁷ rad).
- *Perturabo's refinements:*
  - (a) The old bound was anchored at 0.1° instead of at the size of the shadow (about 5.8° for C3). Measured that way, the amplification at $\delta$ = 0.001° is about 5,800×, which predicts an error of about 6e-5 and matches the measurement. This is Perturabo's back-of-envelope estimate and has not been verified yet. It also combines the ordinary-ray error of about 10⁻⁸ at rtol 10⁻¹² with the 6.4e-5 measured at rtol 10⁻¹⁴, so it needs a check with matched settings. If it holds, the V4 bound becomes ordinary-ray error × (shadow size/$\delta$) × a modest safety factor, and V4 stays a real pass/fail.
  - (b) Firmer wording for the behaviour checks: the log-log slope of error against $\delta$ should be −1 ± 0.2 across the three $\delta$ values, and the near-edge error must shrink by the same factor as the ordinary rays under the same tolerance change. Going from rtol 10⁻¹³ to 10⁻¹⁴ cut the ordinary-ray error by about 5×, not 10×, so there is no fixed expected factor.

**2. How to handle C7's near-pole rays.**

---

## Agreed plan for milestone 1

See [Kerr Milestone 1 Plan](Kerr-Milestone-1-Plan) for the full agreed plan (2026-12-16): method, configurations C0–C9, verification thresholds, and the issues that break it into parts.
