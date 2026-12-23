**Design note (tabled, 2026-12-23)** · [Simulation overview](Kerr-Simulation-Overview)

This page records the 2026-12-23 design discussion and Perturabo's review of multi-frame outputs (short videos, parameter sweeps, camera pans, and panoramas) for Simularity. The feature is **tabled for now** in favor of finishing Milestone 5, locking down the single-frame CLI/config schema (`#57`), and pushing the physics layer further before investing in video ergonomics.

## Core architecture

- **Separate scene config from sequence config.** Keep the black hole / physics scene parameters distinct from the multi-frame trajectory or sweep definition so one scene config can drive both single-frame runs and sequences.
- **Independent, resumable `.npz` frames.** Render each frame to its own `.npz` file containing physical fields so long multi-frame runs can resume cleanly and visual remapping can be rerun without retracing rays.
- **Video assembly strictly downstream.** Keep colormapping, exposure scaling, and video encoding decoupled from ray tracing.
- **Explicit per-frame state list interface.** Have the sequence runner consume an explicit list of per-frame `(event, observer/tetrad, scene)` states. Any generator—kinematic sweeps today, physical worldlines later—can target that same contract without touching the renderer or video assembly pipeline.

## Starting scope: kinematic sweeps before physical worldlines

When this work is un-tabled, start with **kinematic sweeps** (camera-pose and parameter sweeps) rather than physical timelike geodesic worldlines:

- Many of the most useful sequences—sweeping spin $a$, sweeping inclination $\theta_o$, or panning a camera—are not timelike geodesics at all.
- Starting with physical worldlines mixes a new physics problem (16-component parallel-transported tetrads or Marck/Walker–Penrose validation, Fermi–Walker transport for accelerated trajectories, and horizon-entry handling at $r_+$) with building the sequence pipeline itself.
- Building the runner around a per-frame `(event, observer/tetrad, scene)` list lets a worldline generator drop in cleanly as a later milestone.

## Perturabo's critique: four traps to design out up front

1. **Sequence-wide locked exposure (no per-frame auto-scaling).** Auto-normalizing each frame to its own peak flux causes brightness pumping and flicker across frames and erases real relativistic beaming changes when sweeping spin or inclination. Lock exposure and colormap bounds across the entire sequence—either explicitly in the sequence config or from a global min/max pass over the finished `.npz` files before encoding.
2. **Pre-flight validate all $N$ frames before rendering frame 0.** Interpolating $a$, $q$, or $r_o$ can silently push a `static` observer inside the ergosphere or a circular observer inside the photon orbit mid-sweep (for example, frame 47 of 120). Validate every frame's geometry and observer state up front so bad sweeps fail in milliseconds rather than hours into a render.
3. **Avoid Euler/pole gimbal snaps.** Interpolating inclination near $\theta_o = 0$ or azimuth across $\pm\pi$ in raw Boyer–Lindquist angles flips camera roll. Anchor camera orientation in the Cartesian Kerr–Schild frame (using the M3 pinned on-axis basis) and interpolate orientation smoothly (e.g. SLERP or an explicit smooth roll rule).
4. **Do not conflate 360° panoramas with yaw sweeps.** A panning video is a multi-frame yaw sweep; a 360° panorama is a single-frame spherical/equirectangular camera projection. Keep those separate so a single-frame projection is not forced through a multi-frame workflow.

## Sequencing and why this is tabled

During follow-up discussion on where multi-frame outputs belong relative to the rest of the roadmap, Perturabo raised two points that settled the priority:

- **Numerical tests beat video for diagnostics.** You do not need a video pipeline to catch discontinuities across spin or inclination; a numerical smoothness test over a parameter grid catches them far more reliably than eyeballing frames.
- **`#57` is the real prerequisite, not sweeps.** Locking down the single-frame `simularity run` CLI and scene config JSON schema right after Milestone 5 gives every future physics module one stable config/output contract. Multi-frame sweeps can bolt onto that schema cleanly at any later time without retrofitting.

### Agreed roadmap order (2026-12-23)

1. **Milestone 5 (`#51`–`#54`):** Thin equatorial accretion disc and spectral observables (in flight).
2. **`#57` (`simularity run` CLI + scene config JSON):** Establish the single-frame engine control interface and config schema.
3. **Next physics milestones:** Advance the physical model first (such as real XMM-Newton observation comparison, reflection/limb darkening, or volumetric radiative transfer).
4. **Multi-frame outputs (tabled until wanted):** Bolt kinematic sweeps, locked-exposure video assembly, and single-frame equirectangular panoramas onto `#57`'s scene schema; add a physical timelike worldline generator on top of the same per-frame state list later.
