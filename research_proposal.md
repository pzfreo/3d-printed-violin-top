# Inverse-Designed PLA-CF Violin Top with Stradivari-Constrained Outline

**Research proposal — draft v0.1**
Paul Fremantle, 2026-05-27

---

## TL;DR

Take a fixed Stradivari violin outline, f-hole geometry, soundpost position and bass-bar position (all dictated by player ergonomics and the strictly-defined violin form). Treat the *internal* geometry — thickness map, arching profile, bass-bar dimensions — as a high-dimensional design variable. Use FEA modal analysis plus black-box optimisation to find the geometry whose first three free-plate modes match those of a fine wooden violin top, in **PLA-CF** (short carbon-fibre reinforced PLA) rather than spruce. Print, tap-test, iterate.

The novelty is not the optimisation methodology (well established for wood) and not the use of PLA in instruments (a small but real prior literature exists). It is the **combination**: applying inverse modal design to a tonally credible printable polymer, with the optimiser forced to compensate for PLA-CF's very different specific stiffness and orthotropy compared with spruce.

---

## 1. Background and gap

A short literature review (full citations in §8) finds:

1. **FEA-driven inverse design of violin top plates is mature for wood.**
   - Yokoyama & Park (2010) optimise thickness maps to match target nodal lines for violin modes 2 and 5.
   - González et al. (2021, Nature Sci. Reports) train neural networks on geometric parameters → modal frequencies, then invert them via simulated annealing.
   - González et al. (2023, Nature Sci. Reports) use the same recipe to compensate for wood variability in classical guitars.

2. **3D-printed acoustic instruments using FEA exist, but the FEA is shallow.**
   - Damian-Noriega et al. (2023, *Polymers*) run modal FEA on reduced-scale PLA guitar tops in SolidWorks Simulation, but with isotropic material and no print-direction modelling. They explicitly flag this as a limitation.
   - The WPI ASEE 2022 3D-printed violin paper writes down the wave equation but performs **no FEA simulation at all** — it is a CAD + iterative build study.

3. **Carbon-fibre soundboards are not new — but 3D-printed CF soundboards designed by inverse modal optimisation are.**
   - Ono et al. (1990s) and Ovation (since 1976) demonstrated CF composite soundboards. Acoustically they tend toward "harsh" — modes hit but damping spectrum is wrong.
   - Markforged-style continuous-CF FDM and short-CF PLA filaments now give amateurs access to spruce-class specific stiffness.
   - Forte3D / Fiddlershop already sell a CF-printed cello — proof of concept but not modally optimised against any wooden reference.

**The gap.** No published work, as far as a current literature search reveals, combines (i) a fixed traditional violin outline, (ii) an explicit FEA + optimiser inverse-design loop targeting known wooden-violin modal frequencies, and (iii) a 3D-printable CF-reinforced polymer with print-direction-aware material modelling.

---

## 2. Research question

> Given the fixed external constraints of a Stradivari violin (outline, f-hole position and shape, soundpost position, bass-bar position) and the material constraint of PLA-CF, what internal geometry — thickness distribution, arching, bass-bar profile — produces a free-plate eigenspectrum whose first three modes match those of a fine wooden top? And does the resulting printed plate, when tap-tested, behave as the FEA predicts?

A secondary question, conditional on the first succeeding: does the optimised PLA-CF top, assembled into a complete violin, produce a musically credible instrument, or does the damping-spectrum mismatch (the well-known CF "harshness" problem) dominate the result regardless?

---

## 3. Methodology

### 3.1 Fixed inputs

| Quantity | Source |
|---|---|
| Outline | Digitised Stradivari (Strad3D / Sirr & Waddle CT scans, or equivalent open archive) |
| F-hole position and shape | Same source |
| Soundpost foot position | Same source |
| Bass-bar centreline (position only) | Same source |
| Target modal frequencies | Free-plate mode 1 ~80 Hz, mode 2 ~165 Hz, mode 5 ~360 Hz (Hutchins / standard violin-maker tap-tone targets) |

### 3.2 Design variables (parameterisation)

Aiming for ~15 parameters — large enough to be expressive, small enough for Bayesian optimisation to handle in ~100 evaluations:

- **Thickness map**: 5–8 radial/zonal control values, blended smoothly across the plate.
- **Arching profile**: 3–5 control points along the centreline plus 2–3 transverse, fit through a CSRBF or similar.
- **Bass-bar**: height as a function of x (3 control points), length, base width.
- **Edge taper / purfling region**: 1–2 parameters.
- (Optional, advanced) **Print-direction angle** as a 16th continuous variable.

### 3.3 Material model

Two-tier approach:

- **Tier 1 (baseline):** Isotropic homogenised PLA-CF, E ≈ 6–8 GPa, ρ ≈ 1300 kg/m³. Same modelling fidelity as Damian-Noriega 2023 — known-flawed but fast and well-validated against literature.
- **Tier 2 (real contribution):** Transversely isotropic PLA-CF, with stiffness tensor components E₁ (along extrusion) ≈ 8 GPa, E₂ (transverse in-plane) ≈ 5 GPa, E₃ (Z) ≈ 3 GPa, with corresponding shear/Poisson terms. Print direction enters the FEA as an explicit material-frame rotation. This closes the methodological gap Damian-Noriega named.

### 3.4 FEA

- **Solver:** NGSolve / Netgen (already validated in [`3d-printed-spring`](../3d-printed-spring) repo for the orthoplanar spring).
- **Elements:** Quadratic shell or solid-shell elements on the plate geometry.
- **Boundary conditions:** Free-free (suspended plate, tap-tone configuration). This is the violin-makers' working approximation and is what the modal targets in §3.1 correspond to. Assembled-instrument modelling deferred to a follow-up.
- **Mesh convergence:** Verified against an analytical or fine-mesh reference before any optimisation runs.

### 3.5 Optimisation loop

- **Optimiser:** Optuna (TPE / CMA-ES sampler) or scikit-optimize Gaussian-process BO. Not an LLM — LLMs are weak at high-dim continuous gradient-free search.
- **Cost function:** Weighted sum of fractional squared errors on the three target modal frequencies, plus regularisers (min thickness ≥ 1.5 mm, max bass-bar height ≤ 14 mm, smoothness penalty on the thickness map).
- **Budget:** ~100–200 modal solves. At ~1 min per solve, that is a few hours of compute per optimisation run.
- **LLM orchestrator role:** Set up the build123d parametric model, manage failed meshes, diagnose convergence problems, propose better parameterisations between runs. *Not* the optimiser itself.

### 3.6 Manufacturing and validation

- **Print:** PLA-CF on FDM (Bambu X1C / Prusa MK4S class), 0.1 mm layers, walls aligned to optimised grain direction if Tier 2 model is used.
- **Tap-test:** Suspend plate by elastic, strike with calibrated impulse hammer, measure with accelerometer or contact mic. Extract first 3–5 modes via FFT.
- **Pass criterion:** Measured free-plate mode frequencies within ~5% of FEA prediction; FEA prediction within ~10% of wooden-violin target.

---

## 4. Tooling and reuse

| Layer | Tool | Status |
|---|---|---|
| Parametric CAD | build123d + build123d-mcp | Already configured in this workspace |
| Mesher | Netgen | Used in [`3d-printed-spring`](../3d-printed-spring) |
| FEA | NGSolve | Used in [`3d-printed-spring`](../3d-printed-spring) |
| Optimiser | Optuna | New, off-the-shelf |
| Orchestration | Claude Code + MCP | Existing workflow |
| Print | Existing FDM | Existing |
| Tap-test | Impulse hammer + USB scope + Python FFT | Modest hardware purchase |

No new core technology required. The work is integration plus parameterisation plus validation.

---

## 5. Timeline (estimated)

| Phase | Duration | Output |
|---|---|---|
| Strad outline acquisition + clean parametric build123d top | 1 week | Working parametric model on fixed outline |
| NGSolve modal pipeline + mesh convergence study | 1 week | Validated solver on known plate |
| Tier-1 optimisation loop (isotropic PLA-CF) | 1 week | First optimised geometry; convergence diagnostics |
| Print + tap-test of Tier-1 result | 1 week | Measured-vs-predicted modes; go/no-go |
| Tier-2 orthotropic + print-direction parameter | 2 weeks | Methodological-contribution result |
| Writeup | 2 weeks | Draft paper |

≈ **8 weeks** to a paper-grade result, ≈ 4 weeks to a first printable optimised top.

---

## 6. Risks and honest limitations

1. **Modes are coupled — you can't tune mode 1 without moving mode 2 and 5.** González and colleagues are explicit about this. The optimiser handles it (that is what multi-objective black-box solvers are for), but the achievable error floor may be non-zero on all three targets simultaneously. Acceptable; needs to be reported honestly.
2. **Free-plate modes are not the same as assembled-instrument signature modes.** Hitting the tap-tone targets does not guarantee a good-sounding violin. Stage 1 success is methodological; stage 2 (assembled validation) is musical.
3. **PLA-CF damping spectrum is wrong.** Matching modal frequencies is necessary but not sufficient — CF tops historically sound "harsh" because their loss factor curve is wrong. This is a known unsolved problem and is **explicitly out of scope for the inverse-design portion**. Possible future mitigation: multi-material printing with viscoelastic interlayers.
4. **Optimised geometry may be unprintable.** Very thin regions, steep overhangs, or weird arching curvature can defeat FDM. Mitigation: print-process constraints baked into the cost function as soft penalties.
5. **Mesh / solver pathology at extreme geometries.** The orchestrator (LLM + manual review) handles this; expect ~10–20% of evaluations to fail and be discarded.
6. **PLA-CF material data quality is variable.** Datasheet values vs. real measured values diverge significantly between filament brands. Mitigation: tensile-test the actual filament being printed before the Tier-2 run.

---

## 7. Why this is worth doing

- **Concrete artefact:** a printable, instrument-credible violin top that anyone with an FDM printer can reproduce.
- **Methodological:** first reported inverse-modal-design pipeline targeting a 3D-printable polymer with explicit print-direction orthotropy. Closes a gap that Damian-Noriega named in their own future-work section.
- **Reusable infrastructure:** the build123d + NGSolve + Optuna loop is directly transferable to guitar tops, mandolin tops, kalimba tines, and any other plate-mode tonal-design problem.
- **Educational / accessibility:** parallels the WPI 3D-printed-violin motivation — a path toward affordable, credible-sounding student instruments.

---

## 8. References

1. Yokoyama, M. & Park, Y.-S. (2010). *Nodal line optimization and its application to violin top plate design.* Journal of Sound and Vibration. KAIST. <https://koasas.kaist.ac.kr/bitstream/10203/99306/1/000280929700015.pdf>
2. González, S., Salvi, D., Baeza, D., Antonacci, F., Sarti, A. (2021). *A data-driven approach to violin making.* Nature Scientific Reports. <https://www.nature.com/articles/s41598-021-88931-z>
3. González, S. et al. (2023). *Model-predicted geometry variations to compensate material variability in the design of classical guitars.* Nature Scientific Reports. <https://www.nature.com/articles/s41598-023-37943-y>
4. Damian-Noriega, Z. et al. (2023). *Influence of 3D Printing Direction in PLA Acoustic Guitars on Vibration Response.* Polymers, 15(24), 4710. <https://pmc.ncbi.nlm.nih.gov/articles/PMC10747113/>
5. Damian-Noriega, Z. et al. (2024). *An Analysis of the Displacements in 3D-Printed PLA Acoustic Guitars.* Polymers, 16(15), 2108. <https://www.mdpi.com/2073-4360/16/15/2108>
6. Soares et al. (2019). *3D Printing to Innovate the Guitar Design.* <https://www.researchgate.net/publication/333624220>
7. Dollins, C., Scruton, M., Frischling, E., O'Grady, J., Sullivan, J. (2022). *Design, Analysis, and Fabrication of A 3D Printed Violin for the Public.* ASEE Annual Conference. <https://peer.asee.org/design-analysis-and-fabrication-of-a-3d-printed-violin-for-the-public>
8. Ono, T. & Norimoto, M. (1980s–90s). Acoustic characteristics of carbon-fibre-reinforced composites for musical instrument soundboards. (Multiple papers — see ResearchGate listings.)
9. Brémaud, I. (2012). *Acoustical properties of wood in string instruments soundboards and tuned idiophones.* JASA.
10. Hutchins, C. M. (various). Plate-tuning literature — the source of the mode 1 / 2 / 5 free-plate targets used here.
11. Markforged. *Continuous Carbon Fiber* material specification. <https://markforged.com/materials/continuous-fibers/continuous-carbon-fiber>
12. Forte3D / Fiddlershop. *Carbon Fiber 3D Printed Cello.* <https://fiddlershop.com/products/forte3d-carbon-fiber-3d-printed-cello>

---

*This proposal was developed in conversation with Claude (Anthropic) and reflects a literature search current to 2026-05-27. It is a working draft; numbers, scope, and references are expected to be revised before submission.*
