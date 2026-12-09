# Study Guide — Fung, *Biomechanics: Circulation*, Chapter 2
## "The Heart" (pp. 23–107)

Built from the actual chapter text (2nd edition PDF), Dec 9, 2026.
Companion: Anki deck `fung-circulation-ch2.apkg` (20 cards).

---

## The chapter in one sentence

The heart is a pump whose every feature — its wiring, its valves, its wall stress — is set by the same conservation laws as Chapter 1, and the chapter's second half asks the harder question: not just how the pump moves blood, but what stress the wall itself lives under, measured from the heart's hidden **zero-stress state**.

Fung's framing, §2.1: the heart is *"the prime mover of blood."* This chapter is 85 pages — the longest in the book — because the prime mover gets three treatments: the physiology of one beat (§§2.1–2.5), the full equation set (§§2.6–2.8), and the solid mechanics of the wall (§§2.9–2.12).

---

## Section by section

### 2.1 Introduction (pp. 23–26)
- **One beat, in order:** ventricles fill in diastole → the inflow stream *decelerates*, and the pressure field that generates closes the AV valves (§1.5's mechanism, now at work) → muscle contracts, ventricular pressure rises → when ventricular pressure beats aortic/pulmonary pressure, the outflow valves open → ejection → the jet decelerates and closes them → relaxation, and diastole begins again.
- **The puzzle the aorta solves:** LV pressure swings from ~0 to ~120 mmHg, yet aortic pressure barely ripples around a high mean. Stephen Hales (1733) credited aortic **elasticity**; Otto Frank (1899) formalized it as the **Windkessel** ("air vessel") theory, after the old hand-pumped fire engine with its air chamber smoothing the jet.
  - The model: aorta = elastic chamber whose volume change is proportional to pressure (constant K); periphery = rigid tube with constant resistance R. Conservation of inflow then gives:
  > **Q = K·dp/dt + p/R**
  - Solve it and you get aortic pressure from the ventricle's ejection history Q(t). It matches experiments remarkably well — **especially in diastole**.
- **First wall-stress estimate:** model the LV as a thick-walled hemispherical shell (inner radius a, outer radius b). Balancing pressure forces on the projected areas gives the average wall stress:
  > ⟨σ_θ⟩ = (pᵢa² − pₒb²) / (b² − a²)
  - The wall is incompressible, so b follows a — and the punchline is that peak wall stress scales essentially with **pressure × radius²**. Raise either and stress climbs: that is the mechanical seed of **hypertrophy**. (Outside pressure pₒ ≈ pleural pressure — normally slightly negative, but positive in cardiac tamponade.)
- **Starling's law, mechanized:** the number of sarcomeres in a muscle fiber is fixed, so sarcomere length is proportional to heart radius. Maximum isometric tension rises with sarcomere length along the ascending leg of the length–tension curve — so a better-filled (larger) heart contracts harder and reaches a higher systolic pressure. **The law holds only while the operating point stays on that ascending leg.**

### 2.2 Geometry and Materials of the Heart (pp. 27–29)
- Four chambers: thin-walled atria, thick-walled ventricles, fibrous skeleton seating all four valve rings. The **bundle of His is the only muscle connection** between atria and ventricles — remember this when §2.3 routes the signal through it.
- **Valve sizing follows the job:** the AV valves (mitral, tricuspid) are large — they fill the ventricles at low pressure and low velocity. The aortic and pulmonary valves are smaller — they eject at high velocity.
- **Fiber architecture (Streeter):** LV wall fibers rotate continuously through the wall's depth — running apex-to-base (longitudinal) at the epicardium, around the circumference (like lines of latitude) at midwall, and longitudinal again at the endocardium. The wall is a wound, layered structure, not a uniform jelly — §2.10's shear strains and §2.12's layered models both trace back to this.
- Valves are thin collagen membranes; the pericardium is a lubricated sac that limits the heart's excursions.

### 2.3 Electric System (pp. 30–33)
- **SA node** — the pacemaker station (in humans ≈ 25 mm × 3–4 mm × 2 mm). Its **P cells** are the dominant pacemakers; the fetal heart tube is already beating by day 19–20.
- The signal's route and speeds — this section is a table of velocities, and the contrasts are the content:
  - Across the atria: ≈ **1 m/s**
  - Through the AV node's junctional fibers: **0.05 m/s** — twenty times slower. Small fiber diameter + low excitability = the **AV delay**, which lets the atria finish filling the ventricles before they fire. This delay *is* the P-wave-to-QRS interval on the ECG.
  - Bundle of His → bundle branches → **Purkinje fibers: 1–4 m/s** (the fast distribution network)
  - Ventricular muscle, cell to cell: **0.3–0.4 m/s**
- Failure modes: **AV block** (causes include inflammation, drugs — digitalis is named) and **ectopic foci** — backup pacemakers elsewhere in the walls that can initiate beats when the normal path is blocked or the SA node is depressed.

### 2.4 Mechanical Events in a Cardiac Cycle (pp. 34–41)
- The heart is a **coupled** problem: blood flow obeys Navier–Stokes with the moving walls as boundary conditions; the walls obey the solid equations with blood pressure as the load. Neither side solves alone.
- **Normal numbers (Table 2.4:1)** — the right heart runs the same cycle at a fraction of the pressure:

| Quantity | Value |
|---|---|
| LV peak systolic pressure | 100–150 mmHg |
| RV peak systolic pressure | 15–30 mmHg |
| LV end-diastolic volume | 70–100 ml/m² |
| Stroke volume | 40–70 ml/m² |
| Ejection fraction | 0.55–0.80 |
| Cardiac index | 2.8–4.2 L/m²/min |
| Systemic vascular resistance | 770–1500 dyn·s/cm⁵ |
| Pulmonary vascular resistance | 20–120 dyn·s/cm⁵ |

- Because LV pressure ≫ RV pressure, the shared septum bulges into the right ventricle; each wall feels its own **transmural pressure** (chamber pressure − pericardial pressure).
- The cycle drawn four ways: ECG (P = atrial activity, QRS = ventricular depolarization, T = repolarization), the apex cardiogram, the jugular pulse (a, c, x, v, y waves), and the heart sounds S1–S4 — all timed to valve openings and closings, with the aortic **dicrotic notch** marking aortic valve closure.
- **Ventricular function curve:** preload (e.g. end-diastolic pressure) plotted against performance (stroke volume or work) — the clinical form of Starling's law; treatments shift the curve.
- **Pressure–volume loop — the section's centerpiece.** Four phases: filling (the bottom arc traces the *resting* P–V curve; mitral valve opens at its start, closes at its end) → **isovolumetric contraction** (both valves shut, pressure climbs at fixed volume) → ejection → **isovolumetric relaxation**. **The area inside the loop is the stroke work.**
- **The isovolumic pressure line (Suga et al., 1973):** clamp the aorta at various volumes and record the max pressure the ventricle can develop; plotted against volume it's nearly a straight line, and the end-systolic corner of *every* normal loop lands on it — whatever the preload or afterload. It hits the volume axis at ≈ 5 ml (dog). **Epinephrine shifts the line up and left; heart failure shifts it down and right.** It's the chapter's load-independent measure of contractility.
  - Fung's terminological warning: *isovolumic* is not *isometric* — the ventricle changes shape during "isovolumetric" contraction, so fiber length isn't truly constant. It's an approximation.

### 2.5 How Are the Heart Valves Operated? (pp. 42–48)
- Structure first: the aortic valve has three semilunar cusps with the **sinuses of Valsalva** behind them; the mitral has two cusps (anterior/aortic and posterior/mural), chordae tendineae, and papillary muscles. (Leonardo drew these valves accurately a century before Harvey — Fung pauses to admire it.)
- The first correct fluid-mechanical account: **Henderson & Johnson (1912)**, with table-top jet experiments. Lee & Talbot (1979) supplied the math: in a constant-area stream the convective acceleration vanishes, leaving
  > **dU/dt = −(1/ρ)·dp/dx**
  - Decelerate the flow (dU/dt < 0) and the pressure gradient must be positive — pressure rises downstream, and that adverse gradient drives the fluid motion that closes the valve. Chapter 1's §1.5, cashed in.
- **Aortic valve (Bellhouse & Bellhouse):** at opening, part of the jet curls into each sinus of Valsalva and sets up a **vortex** there. The vortex keeps the cusp from plastering against the sinus wall and stands ready: when ejection decelerates, the adverse gradient feeds the sinus flow and carries the cusps together. Peak deceleration comes just before closure.
- **Mitral valve (Lee & Talbot's model ventricle):** the filling jet breaks up, vortices form behind the cusps, a stagnation point appears inside the valve — and the valve finishes closing **50 ms before systole even starts**. No backflow needed, none occurs.
- Model experiments only count if they're dynamically similar: match the **Reynolds number** and the **Strouhal number**, St = L/(UₘT) — cusp length over (peak velocity × beat period). Also called the reduced frequency.
- **So what are the papillary muscles for?** Not operation — the valves open and close hydrodynamically without them (they're ~10% of heart mass, so they must earn it). Laplace's law for a membrane, T₁/r₁ + T₂/r₂ = pᵢ − pₒ, gives the answer: during isovolumetric contraction the papillary muscles shorten, pulling the closed cusps' tension T up and their radii of curvature r down — which raises the ventricular pressure the sealed valve can hold. Fung's verdict: they are **controllers of ventricular pressure** and structural extensions of the membrane, preventing it from inverting like an umbrella in a strong wind.

### 2.6 Equations of Heart Mechanics (pp. 49–64)
- The toolbox chapter-within-the-chapter: Eulerian vs. Lagrangian descriptions, the material derivative, conservation of mass/momentum/energy in index notation, strain measures, Navier–Stokes for an incompressible Newtonian fluid, a subsection on blood rheology's effect, the relaxed myocardium, active contraction, constitutive equations derived from microstructure, viscoelasticity, and **tissue remodeling under stress**.
- **Skim strategy:** like §1.11 in Chapter 1, own the *inventory* — know what each equation is for and that this is where §§2.9–2.12 shop — and let the derivations be reference material. One idea to keep: Fung insists continuum models come in a **hierarchy** (bare eye → microscope → electron microscope), each with its own minimum scale; "density," "stress," and "strain" are defined per scale, and the equations are stochastic below it.

### 2.7 Active Contraction of Heart Muscle (pp. 65–68)
- **Hill's three-element model:** a contractile element (the actin–myosin sliding machinery) in series with a series elastic element (elasticity of the fibers and crossbridges), and that pair in parallel with a parallel element (connective tissue + unstimulated cells).
  > Total force: **F = P + S** (parallel-element force + series/contractile force)
- Sarcomere bookkeeping: L = M + 2C − ξ + η — one myosin filament (M), two actin filaments (C each), minus the overlap ξ, plus the series element's stretch η. Differentiate and you get the kinematic link between muscle shortening rate, sliding rate, and elastic stretch rate.
- Measured behavior: the **resting (parallel-element) tension is exponential in stretch** (Pinto & Fung) — a little stretch past slack length costs a lot of tension, the same exponential stiffening signature as other soft tissues.
- Fung's honesty note: splitting the cell into "active" and "passive" elements is a working hypothesis with *no clear physical foundation* — the elements can't be pointed to in the tissue. Use the model, don't believe the anatomy.

### 2.8 Fluid Mechanics of the Heart (pp. 69–71)
- Instead of a survey, Fung presents an allegory: **Robert T. Jones's pulsating bulb** (1969, 1972) — an idealized ventricle ejecting an inviscid, incompressible fluid, governed by a velocity potential.
- The pressure inside splits into two parts: the **acceleration pressure** (from the flow speeding up and slowing down) and the **Bernoulli pressure**, ρ|v|²/2 — which, in an oscillating flow, pulses at **twice** the frequency of the acceleration part.
- The humbling number: the pressure differences sloshing around *inside* the bulb amount to only **3–5 mmHg**, with acceleration and Bernoulli contributions the same size. The ventricle's internal fluid mechanics is a small-correction game; the wall does the heavy lifting. (For the full numerical treatment, Fung points to Peskin's immersed-boundary computations.)

### 2.9 Solid Mechanics of the Heart (pp. 72–80)
- Baseline: Lamé's classical solution for a pressurized thick-walled sphere (the §2.1 shell, solved exactly). Then Fung takes it apart — literally.
- **Residual stress:** cut a ring of ventricle and it **springs open** (the opening angle); slice the opened piece and it deforms again. The unloaded, no-load heart still carries stress. There is a deeper configuration — the **zero-stress state** — and strain only means something measured from it.
- **Principle of optimal operation** (Fung 1983; Takamizawa & Hayashi's "uniform strain" theory is the same idea): suppose the ventricle is built so every myocyte reaches about the same peak tensile stress at end systole. Then sarcomere lengths must be about equal at end diastole — and therefore about equal in the zero-stress state.
- **The evidence (Rodriquez et al., 1993, rat LV):** in the zero-stress state, sarcomere length is **1.84 ± 0.05 µm and uniform across the wall**. In the intact no-load heart it grades from epicardium to endocardium — precisely the gradient needed to make end-diastolic lengths come out uniform. The hypothesis survives its test.

### 2.10 Experimental Strain Analysis (pp. 81–85)
- How do you measure strain inside a beating wall? Implant tiny markers (gold or lead balls), film them with biplane X-ray cine, and group them into **tetrahedra**: a tetrahedron's six edges give six equations — exactly enough for the **six components of Green's strain tensor**. (Sonomicrometer triplets are the quicker, lower-detail alternative.)
- What the data say about the LV in systole:
  - Circumferential strain is negative — the wall **shortens** around the circumference.
  - Radial strain is strongly positive — the wall **thickens**, even during the isovolumic phases.
  - **All three shear strains are real and sizable.** Surfaces that start perpendicular to the wall don't stay perpendicular — so **Kirchhoff's thin-shell hypothesis fails**: the left ventricle is not a thin shell, and shell-theory shortcuts will lie to you.
- Disease signature: occlude the LAD and within a few beats the ischemic region stops shortening — it **lengthens and thins** in systole instead, and the shear strains flip sign. Strain analysis sees ischemia mechanically, immediately.
- NMR imaging is named as the coming noninvasive method (the book predates routine cardiac MRI strain imaging).

### 2.11 Constitutive Equations of the Materials of the Heart (pp. 86–87)
- The honest-gap section. Decades of effort have produced **no handbook** of heart-material laws and constants. The obstacles, in Fung's list: the structure is too complex and multi-material; dissection injures the tissue; cutting off blood flow changes it; the Hill-model element split is nonunique; and the tissue **remodels** — composition, structure, and zero-stress state all drift under stress, with edema on top.
- The deep problem: **there is no stress gauge.** Strain can be measured (§2.10); stress never can, directly. Stress exists in practice only as the output of a boundary-value problem — assume a constitutive law, solve, compare against measured motion, adjust. Identifying the law *is* an inverse problem.
- Fung's prescription: do as many **in vivo** tests as possible — including deliberately bending the wall with concentrated loads to sweep stress and strain over wide ranges.

### 2.12 Stress Analysis (pp. 88–95)
- With no stress gauge, stress analysis = computation: finite elements above all (the McCulloch–Omens–Guccione school), fed by §2.6's equations, §2.11's candidate laws, and §2.10's strain data for validation.
- **Match the model to the question** (Table 2.12:1): a rough average needs only a homogenized Laplace-style estimate; local stress in ischemia or remodeling demands geographic detail *and* the zero-stress state.
- The compartment doctrine: a wall's layers (for a vessel: intima, media, adventitia) are separate continua, **each with its own zero-stress state**. Build each from its own zero-stress configuration and cement them together into the in-vivo body — displacements come out continuous, but **strains jump at the borders**, because each layer's strain is measured from a different reference. The no-load state, Fung insists, "has no physiological significance" and needn't appear in the analysis at all.

---

## The three results that run the chapter

1. **Windkessel (§2.1):** Q = K·dp/dt + p/R — the elastic aorta plus a constant peripheral resistance turns the ventricle's pulses into the aorta's smooth, high-mean pressure.
2. **Wall stress & Starling (§2.1):** average circumferential wall stress ⟨σ_θ⟩ = (pᵢa² − pₒb²)/(b² − a²), so stress grows with pressure *and* radius — and because sarcomere length tracks radius on a fixed sarcomere count, a fuller heart also contracts harder (until it slides off the length–tension curve's ascending leg).
3. **The P–V loop (§2.4):** the loop's area is the stroke work, and every loop's end-systolic corner sits on one load-independent isovolumic pressure line — contractility you can read off a graph.

## Numbers worth memorizing

| Fact | Value |
|---|---|
| LV / RV peak systolic pressure | 100–150 / 15–30 mmHg |
| Ejection fraction (rest) | 0.55–0.80 |
| Atrial conduction velocity | ≈ 1 m/s |
| AV junctional fiber velocity | 0.05 m/s |
| Purkinje fiber velocity | 1–4 m/s |
| Myocardium cell-to-cell velocity | 0.3–0.4 m/s |
| Mitral valve closure lead time | complete 50 ms before systole |
| Pressure differences inside Jones's bulb | 3–5 mmHg |
| Zero-stress sarcomere length (rat LV) | 1.84 ± 0.05 µm, uniform across wall |
| Papillary muscles' share of heart mass | ≈ 10% |
| Isovolumic pressure line volume intercept (dog) | ≈ 5 ml |

## Traps the chapter sets (and the Anki deck tests)

- **Papillary muscles do not operate the valves** — deceleration closes them (§1.5's mechanism); the papillary muscles tension the closed membrane and keep it from inverting.
- **No-load is not zero-stress** — an unloaded ventricle still springs open when cut. Strain measured from the wrong reference is wrong strain.
- **Isovolumic is not isometric** — volume is constant; shape, and therefore fiber length, is not.
- **The ventricle is not a thin shell** — transverse shear is large (§2.10), so Kirchhoff-based shell shortcuts fail.
- **Stress cannot be measured** — only strain can. Every stress number in cardiology is a model's output, not a gauge's reading.
- **Starling's law has a domain** — it dies when the operating point leaves the ascending leg of the length–tension curve.
- **The Windkessel's R is a modeling choice** — constant peripheral resistance is what makes the equation solvable and diastole predictable; real resistance is regulated minute to minute (§1.7).

## Problems worth attempting (end of chapter)

- **2.3** The spherical-shell left ventricle, end to end — passive stress, active stress, sarcomere length from Fig. 2.1:3. The chapter in one problem. *(§§2.1, 2.9)*
- **2.15** The aortic and pulmonary valves have no papillary muscles — so how do *they* hold pressure when closed? Laplace's law applied to semilunar cusps. *(§2.5)*
- **2.5** Dimensional analysis of a stenotic valve → the Gorlin-style formula for valve area from pressure drop and flow. The best clinical payoff in the set. *(§2.5)*
- **2.13 / 2.14** Formulating finite elements for the myocardium at rest and in contraction — what information does the computation actually need? *(§2.12)*
- **2.9** Lee & Talbot's rigid-flap mitral model blows up at the instant of closing (infinite velocity, closure impossible without regurgitation) — fix the theory with flexible, curved leaflets. *(§2.5)*
- The remaining problems (2.16–2.31 range widely — membranes, bone, skin surgery, oxygenators) are Fung's general biomechanics gymnasium; attempt as appetite allows.
