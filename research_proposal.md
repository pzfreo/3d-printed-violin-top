# Inverse-Designed PLA-CF Violin Top with Stradivari-Constrained Outline

**Research proposal — draft v0.2**
Paul Fremantle, 2026-05-27

---

## TL;DR

Take a fixed Stradivari violin outline (player ergonomics) plus a small set of acoustically load-bearing constraints — bridge position/area/height, soundpost position and area, f-hole total area and centroid — and let everything else (thickness map, arching profile, bass-bar existence and form, internal structure) be design variables. Use FEA modal analysis plus a black-box or topology optimiser to find geometries whose first three free-plate modes match those of a fine wooden violin top, in **PLA-CF** (short carbon-fibre reinforced PLA) rather than spruce. Print, tap-test, iterate.

The proposal is staged across three increasing levels of design freedom:

- **Stage 1** — parametric (~15 design variables), classical bass-bar-and-arching assumption preserved.
- **Stage 2** — relaxed parametric (~50–100 variables), bass-bar assumption dropped, rib-like structure free to emerge.
- **Stage 3** — full topology optimisation (~10⁴ variables), only bridge, soundpost and f-hole-area/centroid/perimeter constraints fixed.

The novelty is not the optimisation methodology (well established for wood) and not the use of PLA in instruments (a small but real prior literature exists). It is the **combination**: applying inverse modal design to a tonally credible printable polymer, with the optimiser forced to compensate for PLA-CF's very different specific stiffness and orthotropy compared with spruce — and, at Stage 3, asking what an *unconstrained* PLA-CF violin top actually wants to look like.

---

## 1. Background and gap

A short literature review (full citations in §11) finds:

1. **FEA-driven inverse design of violin top plates is mature for wood — but stays inside the parametric violin form.**
   - Yokoyama & Park (2010) optimise thickness maps to match target nodal lines for violin modes 2 and 5.
   - González et al. (2021, *Nature Sci. Reports*) train neural networks on geometric parameters → modal frequencies, then invert them via simulated annealing.
   - González et al. (2023, *Nature Sci. Reports*) use the same recipe to compensate for wood variability in classical guitars.
   - **None** of these papers permits the bass bar, arching, or general internal structure to be free.

2. **Topology optimisation has been applied to violin bridges, but not to soundboard plates.**
   - Bécache et al. and related SIMP-based work optimise frequency response of violin bridges with full material-distribution freedom.
   - Stiffness-optimised plate/shell topology is a mature field in mechanical engineering generally (Du & Olhoff, Huang & Xie, Allaire & Jouve).
   - No published work applies SIMP / level-set topology optimisation to a violin or guitar **top plate** with bridge + soundpost + f-hole constraints only.

3. **3D-printed acoustic instruments using FEA exist, but the FEA is shallow.**
   - Damian-Noriega et al. (2023, *Polymers*) run modal FEA on reduced-scale PLA guitar tops in SolidWorks Simulation, but with isotropic material and no print-direction modelling. They explicitly flag this as a limitation.
   - The WPI ASEE 2022 3D-printed violin paper writes down the wave equation but performs **no FEA simulation at all** — it is a CAD + iterative build study.

4. **Carbon-fibre soundboards are not new — but 3D-printed CF soundboards designed by inverse modal optimisation are.**
   - Ono et al. (1990s) and Ovation (since 1976) demonstrated CF composite soundboards. Acoustically they tend toward "harsh" — modes hit but damping spectrum is wrong.
   - Markforged-style continuous-CF FDM and short-CF PLA filaments now give amateurs access to spruce-class specific stiffness.
   - Forte3D / Fiddlershop already sell a CF-printed cello — proof of concept but not modally optimised against any wooden reference.

**The gap.** No published work, as far as a current literature search reveals, combines (i) a fixed traditional violin outline plus acoustically minimal constraints, (ii) an FEA + optimiser inverse-design loop (parametric *or* free-topology) targeting known wooden-violin modal frequencies, and (iii) a 3D-printable CF-reinforced polymer with print-direction-aware material modelling.

---

## 2. Research questions

**Primary (Stage 1):**

> Given the fixed external constraints of a Stradivari violin (outline, f-hole position and shape, soundpost position, bass-bar position) and the material constraint of PLA-CF, what internal geometry — thickness distribution, arching, bass-bar profile — produces a free-plate eigenspectrum whose first three modes match those of a fine wooden top? And does the resulting printed plate, when tap-tested, behave as the FEA predicts?

**Bolder (Stages 2 and 3):**

> If the bass-bar and arching assumptions are progressively relaxed — eventually all the way to free material distribution constrained only by bridge position/area/height, soundpost position/area, and f-hole total area plus centroid plus perimeter floor — what structures emerge? Does the optimiser rediscover a Strad-like form (validating centuries of luthier intuition), or does PLA-CF want to be something genuinely different?

**Secondary (conditional on the above succeeding):**

> Does the optimised PLA-CF top, assembled into a complete violin, produce a musically credible instrument, or does the damping-spectrum mismatch (the well-known CF "harshness" problem) dominate the result regardless?

---

## 3. Scope and staging

The work is deliberately staged. Each stage delivers a stand-alone result, even if later stages are not reached.

| Stage | Design freedom | Method | Outcome |
|---|---|---|---|
| **1** | ~15 parameters: thickness map, arching, bass-bar profile, edge taper. Outline + f-holes (position + shape) + soundpost + bass-bar position fixed. | Bayesian / CMA-ES optimisation, ~100–200 modal solves | First printable optimised top; validates pipeline |
| **2** | ~50–100 parameters: dense thickness map, free arching surface, optional emergent ribbing. No bass-bar assumption. F-holes still fixed in position + shape. | Same optimiser family at higher dimension, or evolutionary | Reveals whether non-traditional structures can match the modal targets |
| **3** | ~10⁴ parameters: free material density per finite element. Constraints reduced to bridge (position, area, height), soundpost (position, area), f-holes (area + centroid + perimeter floor — see §4). | SIMP topology optimisation with adjoint gradients; differentiable-physics FEA + autodiff | Answers what PLA-CF "wants to be" with no inherited tradition |

This is risk-management. Stage 1 is the insurance policy: a working pipeline and a publishable result on its own. Stage 3 is the high-risk-high-reward target. Stages 2 and 3 are explicitly conditional on Stage 1 success.

---

## 4. F-hole constraints — first and second order

The f-holes carry two coupled acoustic roles. Fixing them naively to total area only is sufficient at first order but silently loses ~3 dB of bass radiation in the worst case. The analysis below sets the constraint set used at Stage 3.

### 4.1 First order: Helmholtz frequency depends on total area

The body's air resonance (A0 mode, ~280 Hz on a violin) follows

  f₀ = (c / 2π) × √(A / (V × L_eff))

where A is total f-hole area, V is body volume (set by outline + back plate), and L_eff is effective neck length (top thickness near the holes plus end corrections). To first order, fixing **A** preserves the Helmholtz frequency regardless of hole shape or position.

### 4.2 Second order: shape sets radiation efficiency

Nia, Jain, Liu, Bertschinger et al. (2015, *Proc. Roy. Soc. A*) showed that the *elongated* f-hole geometry gives approximately **2× the acoustic conductance** of a circular hole of equal area. They traced this through the historical evolution from medieval round holes → C-holes → f-holes and showed it tracks measured radiation efficiency. Constraining only area lets the optimiser default to two large round holes — Helmholtz-frequency-correct, but losing the historically-evolved radiation gain.

### 4.3 Third order: position couples to mode 5

The f-holes sit in the C-bout between the bridge feet, precisely where mode 5's nodal pattern lives. They act as a structural stiffness break that tunes mode 5 in addition to being an acoustic port. Relocating them changes the coupling between structural and air modes.

### 4.4 Chosen constraint set for Stage 3

Total f-hole **area** + **centroid position** + **minimum perimeter floor** (encoding the elongated-shape efficiency gain). This gives the optimiser freedom to morph hole curves while preserving Helmholtz frequency, mode-5 coupling, and the Nia-et-al. radiation efficiency — without needing an explicit acoustic-radiation term in the cost function to avoid the degenerate "two big circles" answer.

---

## 5. Methodology — Stage 1 (parametric)

### 5.1 Fixed inputs

| Quantity | Source |
|---|---|
| Outline | Digitised Stradivari (Strad3D / Sirr & Waddle CT scans, or equivalent open archive) |
| F-hole position and shape | Same source |
| Soundpost foot position | Same source |
| Bass-bar centreline (position only) | Same source |
| Target modal frequencies | Free-plate mode 1 ~80 Hz, mode 2 ~165 Hz, mode 5 ~360 Hz (Hutchins / standard violin-maker tap-tone targets) |

### 5.2 Design variables (parameterisation)

Aiming for ~15 parameters — large enough to be expressive, small enough for Bayesian optimisation to handle in ~100 evaluations:

- **Thickness map**: 5–8 radial/zonal control values, blended smoothly across the plate.
- **Arching profile**: 3–5 control points along the centreline plus 2–3 transverse, fit through a CSRBF or similar.
- **Bass-bar**: height as a function of x (3 control points), length, base width.
- **Edge taper / purfling region**: 1–2 parameters.
- (Optional, advanced) **Print-direction angle** as a 16th continuous variable.

### 5.3 Material model

Two-tier approach:

- **Tier 1 (baseline):** Isotropic homogenised PLA-CF, E ≈ 6–8 GPa, ρ ≈ 1300 kg/m³. Same modelling fidelity as Damian-Noriega 2023 — known-flawed but fast and well-validated against literature.
- **Tier 2 (real contribution):** Transversely isotropic PLA-CF, with stiffness tensor components E₁ (along extrusion) ≈ 8 GPa, E₂ (transverse in-plane) ≈ 5 GPa, E₃ (Z) ≈ 3 GPa, with corresponding shear/Poisson terms. Print direction enters the FEA as an explicit material-frame rotation. This closes the methodological gap Damian-Noriega named.

### 5.4 FEA

- **Solver:** NGSolve / Netgen (already validated in [`3d-printed-spring`](../3d-printed-spring) repo for the orthoplanar spring).
- **Elements:** Quadratic shell or solid-shell elements on the plate geometry.
- **Boundary conditions:** Free-free (suspended plate, tap-tone configuration). This is the violin-makers' working approximation and is what the modal targets in §5.1 correspond to. Assembled-instrument modelling deferred to a follow-up.
- **Mesh convergence:** Verified against an analytical or fine-mesh reference before any optimisation runs.

### 5.5 Optimisation loop

- **Optimiser:** Optuna (TPE / CMA-ES sampler) or scikit-optimize Gaussian-process BO. Not an LLM — LLMs are weak at high-dim continuous gradient-free search.
- **Cost function:** Weighted sum of fractional squared errors on the three target modal frequencies, plus regularisers (min thickness ≥ 1.5 mm, max bass-bar height ≤ 14 mm, smoothness penalty on the thickness map).
- **Budget:** ~100–200 modal solves. At ~1 min per solve, that is a few hours of compute per optimisation run.
- **LLM orchestrator role:** Set up the build123d parametric model, manage failed meshes, diagnose convergence problems, propose better parameterisations between runs. *Not* the optimiser itself.

### 5.6 Manufacturing and validation

- **Print:** PLA-CF on FDM (Bambu X1C / Prusa MK4S class), 0.1 mm layers, walls aligned to optimised grain direction if Tier 2 model is used.
- **Tap-test:** Suspend plate by elastic, strike with calibrated impulse hammer, measure with accelerometer or contact mic. Extract first 3–5 modes via FFT.
- **Pass criterion:** Measured free-plate mode frequencies within ~5% of FEA prediction; FEA prediction within ~10% of wooden-violin target.

---

## 6. Methodology — Stages 2 and 3 (bolder)

### 6.1 Stage 2: relaxed parametric

Same FEA and optimiser pipeline as Stage 1, but:

- **Drop the bass-bar assumption.** Replace it with a denser thickness map (~40–60 radial × tangential zones) that lets rib-like structures emerge if the optimiser wants them. Note that the bass bar is structurally load-bearing (string tension on the bass side), not just acoustic; without it, mode 5 loses much of its anisotropy unless the optimiser compensates via emergent thickness ridges or material orientation.
- **Free arching surface** parameterised by ~20 NURBS / RBF control points instead of 8.
- **Optional asymmetric thickness** — bass side vs treble side independent.
- F-holes still fixed in position and shape (Stage 1 level), to keep the result comparable.
- Same Optuna / CMA-ES family of optimisers; larger budget (~500–1000 modal solves).

### 6.2 Stage 3: free-topology with bridge + soundpost + f-hole constraints

The bold form of the research question.

**Fixed:**
- Outline (player ergonomics)
- Bridge footprint area, position, and height (string mechanics)
- Soundpost contact area and position (back-plate coupling)
- F-hole total area + centroid + minimum perimeter (per §4)

**Free:** everything else — material density per finite element, allowed to take any value in [0,1] with SIMP penalisation.

**Method:**

- **SIMP topology optimisation** with mode-tracking constraints to prevent eigenvalue swapping during optimisation (modal assurance criterion (MAC) as a side constraint).
- **Adjoint-based gradient evaluation** through the modal solve — required at this dimension; black-box optimisers don't scale to 10⁴ design variables.
- **Acoustic-radiation term in the cost function** alongside the modal-frequency term. Monopole mobility or surface-normal-velocity-integrated radiation efficiency, evaluated at the bridge-foot excitation. (Even with the f-hole perimeter floor, an explicit radiation term is safer at Stage 3.)
- **Manufacturing constraints** baked in as filters: minimum feature size (FDM nozzle limit), draft-angle preferences (avoid overhangs needing support), connectivity (no disconnected islands).

**Tooling:** dolfin-adjoint or JAX-FEM for the differentiable solve; tofea or a custom SIMP loop for the topology update. All open source.

**Compute:** days to weeks per converged run, not hours.

**Three honest possible outcomes:**

1. **Optimiser rediscovers a Strad-like shape.** Strongly validating result — quantifies how close traditional design is to the unconstrained optimum for PLA-CF.
2. **Optimiser converges to a structurally novel form that hits all targets and is printable.** Best surprise result — basis for a paper and a new instrument.
3. **Optimiser finds degenerate solutions that satisfy formal targets but produce a poor radiator.** Most likely first attempt — informs which extra terms must be added to the cost function. Itself a contribution if reported honestly.

---

## 7. Tooling and reuse

| Layer | Tool | Status |
|---|---|---|
| Parametric CAD | build123d + build123d-mcp | Already configured in this workspace |
| Mesher | Netgen | Used in [`3d-printed-spring`](../3d-printed-spring) |
| FEA (Stages 1–2) | NGSolve | Used in [`3d-printed-spring`](../3d-printed-spring) |
| FEA (Stage 3 — differentiable) | dolfin-adjoint / JAX-FEM | New, off-the-shelf |
| Optimiser (Stages 1–2) | Optuna | New, off-the-shelf |
| Topology optimiser (Stage 3) | tofea or custom SIMP loop | New, off-the-shelf |
| Orchestration | Claude Code + MCP | Existing workflow |
| Print | Existing FDM | Existing |
| Tap-test | Impulse hammer + USB scope + Python FFT | Modest hardware purchase |

No new core technology required. The work is integration plus parameterisation plus validation.

---

## 8. Timeline (estimated)

| Phase | Duration | Output |
|---|---|---|
| Strad outline acquisition + parametric build123d top | 1 week | Working parametric model on fixed outline |
| NGSolve modal pipeline + mesh convergence study | 1 week | Validated solver on known plate |
| Stage 1 optimisation (Tier-1 isotropic PLA-CF) | 1 week | First optimised geometry; convergence diagnostics |
| Print + tap-test Stage 1 result | 1 week | Measured-vs-predicted modes; go/no-go |
| Stage 1 Tier-2 (orthotropic + print-direction) | 2 weeks | First methodological-contribution result |
| **Stage 1 writeup** | 2 weeks | Draft paper #1 |
| Stage 2 relaxed-parametric optimisation + validation | 3 weeks | First non-traditional optimised top; printable |
| Stage 3 SIMP topology optimisation pipeline | 4 weeks | Differentiable modal solve working end-to-end |
| Stage 3 production runs + printable post-processing | 2 weeks | Topology-optimised top; printed and tap-tested |
| **Stage 3 writeup** | 2 weeks | Draft paper #2 |

≈ **8 weeks** to first printable optimised top + Stage 1 paper draft.
≈ **19 weeks** total to Stage 3 result + second paper draft.

Stages 2 and 3 are conditional on Stage 1 success.

---

## 9. Risks and honest limitations

1. **Modes are coupled — you can't tune mode 1 without moving mode 2 and 5.** González and colleagues are explicit about this. The optimiser handles it (that is what multi-objective black-box solvers are for), but the achievable error floor may be non-zero on all three targets simultaneously. Acceptable; needs to be reported honestly.
2. **Free-plate modes are not the same as assembled-instrument signature modes.** Hitting the tap-tone targets does not guarantee a good-sounding violin. Methodological success at any stage is not the same as musical success; assembled-instrument validation is deferred future work.
3. **PLA-CF damping spectrum is wrong.** Matching modal frequencies is necessary but not sufficient — CF tops historically sound "harsh" because their loss factor curve is wrong. This is a known unsolved problem and is **explicitly out of scope for the inverse-design portion**. Possible future mitigation: multi-material printing with viscoelastic interlayers.
4. **Optimised geometry may be unprintable.** Very thin regions, steep overhangs, or weird arching curvature can defeat FDM. Mitigation: print-process constraints baked into the cost function as soft penalties.
5. **Mesh / solver pathology at extreme geometries.** The orchestrator (LLM + manual review) handles this; expect ~10–20% of evaluations to fail and be discarded.
6. **PLA-CF material data quality is variable.** Datasheet values vs. real measured values diverge significantly between filament brands. Mitigation: tensile-test the actual filament being printed before any Tier-2 run.
7. **(Stage 3) Topology optimisation may find "modally correct but acoustically dead" solutions.** With ~10⁴ free parameters the optimiser can satisfy three modal targets without producing a good radiator. Mitigations: the f-hole perimeter floor from §4, plus an explicit acoustic-radiation efficiency term in the cost function.
8. **(Stage 3) Adjoint differentiable-physics FEA is a learning curve.** dolfin-adjoint / JAX-FEM are real tools but require care, particularly around eigenvalue derivatives and mode tracking across iterations. Budget time for this; it is the riskiest step.
9. **(Stage 3) Mode-swapping during optimisation.** As geometry changes, the order of eigenmodes can swap, confusing the cost function. Standard mitigation is MAC-based mode tracking; well-published.
10. **(Stage 3) Structural integrity at high f-hole-area-only constraint.** Without the bass-bar assumption and with f-hole shape free, the optimiser must rediscover a way to spread bass-side string-tension load. Failure mode: tops that pass the modal targets but cannot survive being strung up. Mitigation: include a static-stress constraint (von Mises under nominal string tension < material limit) alongside the modal terms.

---

## 10. Why this is worth doing

- **Concrete artefact:** a printable, instrument-credible violin top that anyone with an FDM printer can reproduce.
- **Methodological — Stage 1:** first reported inverse-modal-design pipeline targeting a 3D-printable polymer with explicit print-direction orthotropy. Closes a gap that Damian-Noriega named in their own future-work section.
- **Methodological — Stage 3:** first reported free-topology optimisation of a violin top plate, with bridge/soundpost/f-hole constraints derived from acoustic-physics first principles rather than tradition. Resolves an open question about how close traditional luthier design is to the formal optimum.
- **Reusable infrastructure:** the build123d + NGSolve + Optuna + SIMP loop is directly transferable to guitar tops, mandolin tops, kalimba tines, and any other plate-mode tonal-design problem.
- **Educational / accessibility:** parallels the WPI 3D-printed-violin motivation — a path toward affordable, credible-sounding student instruments.

---

## 11. References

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
13. Nia, H. T., Jain, A. D., Liu, Y., Alam, M.-R., Barnas, R., Makris, N. C. (2015). *The evolution of air resonance power efficiency in the violin and its ancestors.* Proceedings of the Royal Society A, 471: 20140905. (MIT acoustics group — quantifies the radiation-efficiency gain of the elongated f-hole shape.)
14. Bécache, E. et al. *Topology optimization for a frequency response and its application to a violin bridge.* <https://www.researchgate.net/publication/257335173>
15. Du, J. & Olhoff, N. *Topological design of freely vibrating continuum structures for maximum values of simple and multiple eigenfrequencies and frequency gaps.* (Foundational SIMP-for-modal reference.)
16. Huang, X., Xie, Y. M. *Evolutionary Topology Optimization of Continuum Structures.* Wiley. (Standard reference for evolutionary topology optimisation.)
17. Allaire, G., Jouve, F. *A level-set method for vibration and multiple loads structural optimization.* (Level-set alternative to SIMP for modal problems.)

---

*This proposal was developed in conversation with Claude (Anthropic) and reflects a literature search current to 2026-05-27. It is a working draft; numbers, scope, and references are expected to be revised before submission.*
