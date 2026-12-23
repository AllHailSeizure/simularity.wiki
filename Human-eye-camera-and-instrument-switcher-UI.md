**Design note (tabled, 2026-12-23)** · [Simulation overview](Kerr-Simulation-Overview)

This page records the 2026-12-23 design discussion and Perturabo's physics critique of a **human-eye radiometric camera** and a **dynamic scientific-instrument switcher UI** for Simularity. Both are **tabled for now**—the dynamic switcher implies designing a UI (which deserves dedicated, careful scoping on what is and is not needed), and Milestone 7 is moving directly to **3D volumetric radiative transfer + EHT 230 GHz radio interferometry** first.

## Core idea: dynamic instrument switching over one physical run

Because the ray tracer saves physical per-pixel fields (`r, g, g_inf, mu_em, T_eff, ΔΩ`, crossing order) into a single `.npz` archive, every scientific instrument is a fast downstream projection over the same cached simulation—no re-tracing needed to switch views:

- **Bare human eye (`ND 0`):** shows viscerally why a real astrophysical accretion disc is an extreme energy source (blindingly clipped white + glare).
- **Spacecraft / solar visor (`ND 5–8`):** attenuates luminance neutrally to reveal the real Doppler-beamed thermal color gradient and inner-disc structure.
- **X-ray spectrometer (XMM-Newton EPIC-pn, M6):** collapses the unresolved disc into a `3.0–10.0 keV` count spectrum with band-to-disc attribution.
- **Radio interferometer (EHT 230 GHz, M7):** convolves optically thin millimetre synchrotron emission through an interferometric beam / visibility sampler.
- **Raw physical diagnostics:** displays unclipped physical flux, redshift $g$, or crossing order $n$.

## Perturabo's physics catches (must be preserved when un-tabled)

1. **Bare-eye luminance on an optically thick thin disc almost never lands in the human visual window.**
   - For a blackbody disc, $I_{\nu,\text{obs}} = g^3 B_\nu(\nu/g, T_{\text{eff}}) = B_\nu(\nu, g\,T_{\text{eff}})$ is independent of observer distance $r_o$ as long as the disc is resolved (moving farther away shrinks angular size, not per-pixel luminance).
   - Under CIE 1931 $V(\lambda)$, the entire span from rod threshold ($6.7 \times 10^{-7}\,\text{cd/m}^2$ at $600\,\text{K}$) through mesopic ($1.2 \times 10^{-3}\text{–}2.7\,\text{cd/m}^2$ at $750\text{–}1000\,\text{K}$) to retinal saturation ($\sim 1.2 \times 10^5\,\text{cd/m}^2$ at $1800\,\text{K}$) is only $g\,T_{\text{eff}} \approx 600\text{–}1800\,\text{K}$.
   - Typical astrophysical Novikov–Thorne discs sit at $10^4\text{–}10^7\,\text{K}$ ($1.3 \times 10^{10}$ to $6.5 \times 10^{13}\,\text{cd/m}^2$, i.e. $7\times$ to $35{,}000\times$ the Sun's surface).
   - **Design requirement:** Keep true radiometric luminance ($\text{cd/m}^2$) as the physical ground truth, and pair it with an explicit **neutral-density filter / viewport attenuation** control (`ND 0` bare eye up to `ND 5–8` solar/welding visor) rather than non-physical auto-exposure or fake $T_{\text{eff}}$ rescaling.

2. **Do not bolt a resolved human-eye camera onto M6.1's distant-observer flux bridge.**
   - M6.1 is a distant-observer cosmological flux bridge $(M, D_L, z)$ that integrates over the disc to produce unresolved flux $F_E$.
   - A resolved optical/eye camera at finite $r_o$ needs **per-pixel spectral radiance** $I_\nu(\text{pixel}) = g^3 I_{\nu,\text{em}}(\nu/g)$ using the finite-$r_o$ redshift factor $g$, with pixel solid angle $\Delta\Omega$ entering only for ocular PSF / veiling-glare convolution and sub-pixel features—not $D_L$ or $z$.
   - **Design requirement:** Give the optical/eye camera its own finite-$r_o$ radiometric layer consuming per-pixel $(g, T_{\text{eff}}, \Delta\Omega)$ directly, and keep M6.1 strictly for distant-observer flux instruments.

## Why this is tabled

- A dynamic instrument switcher implies building an interactive UI, which should be deliberately designed once the core instruments (XMM-Newton in M6, EHT 230 GHz in M7) exist and we know exactly what controls and views are genuinely needed.
