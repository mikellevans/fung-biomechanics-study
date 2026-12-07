# Study Guide — Fung, *Biomechanics: Circulation*, Chapter 1
## "Physical Principles of Circulation" (pp. 1–22)

Built from the actual chapter text (2nd edition PDF), Dec 6, 2026.
Companion: Anki deck `fung-circulation-ch1.apkg` (20 cards).

---

## The chapter in one sentence

The whole circulation runs on three bookkeeping rules — conservation of **mass, momentum, and energy** — and this chapter cashes each one out into a usable law: continuity, the equation of motion, and the energy (generalized Bernoulli) equation.

Fung's own moral, §1.1: *"There is nothing more cost effective than learning the general principles and remembering to apply them."* The Greeks knew the anatomy and still missed circulation because they never applied conservation of mass. Harvey did — and won.

---

## Section by section

### 1.1 Conservation Laws (p. 1)
- **Mass:** whatever flows in must flow out.
  - At any junction: flows in = flows out (Kirchhoff's rule, same as electric circuits).
  - In one tube, steady flow: average speed is **inversely proportional to cross-sectional area**. Narrow → fast; wide total area → slow.
- **Momentum:** momentum changes only when a force acts (Newton's law). This becomes the equation of motion in §1.3.
- **Energy:** the heart's work is fully accounted for. This becomes the energy balance in §1.11.

### 1.2 Forces That Drive or Resist Blood Flow (pp. 1–3)
- **Pressure does not move blood. The pressure *gradient* does.** (Difference in pressure between two points, per unit distance.)
- Driving forces: pressure gradient + gravity.
- Resisting forces: shear forces from blood's viscosity, and turbulence.
- Vocabulary that matters:
  - **Stress** = force ÷ area (unit: Pascal). Two kinds: *normal* stress (perpendicular) and *shear* stress (tangential).
  - Pressure is a normal stress.
  - In steady flow, pressure force and shear force **balance**. Out of balance → the fluid accelerates or decelerates.
  - Vessel size is itself a function of pressure — a feedback loop that can have dramatic effects (preview of the lung, §1.3).

### 1.3 Newton's Law of Motion Applied to a Fluid (pp. 3–6)
- The chapter's master equation, in Fung's words:
  > Density × (transient acceleration + convective acceleration) = −pressure gradient + divergence of stresses + gravity per unit volume
- **Transient acceleration** = velocity changing with *time* at a fixed place (the pulse; ∂u/∂t).
- **Convective acceleration** = velocity changing because the particle *moves into* a region of different speed (narrowings, entrances, valve jets).
- Turbulence, defined here: the difference between one heartbeat's velocity record and the ensemble average of many beats. Random motion — statistically predictable, individually unpredictable.
- **Gravity is not a footnote:** blood pressure at any point = pumping pressure + gravity (hydrostatic) term − frictional losses.
  - Worked example: the upright lung. Pressure at the apex is lower than at the base by (lung height × g × blood density). Compliant capillaries there may carry **virtually no flow at the apex, full flow at the base**.

### 1.4 Importance of Turbulence (pp. 6–8)
- Flow vocabulary: *steady* (time-independent), *unsteady*, *turbulent* (stochastic — eddies within eddies), *laminar* (not turbulent).
- Reality check: flow in the aorta is turbulent and unsteady. Blood flow is laminar **only in sufficiently small vessels**.
- Why turbulence costs:
  - It dissipates energy; resistance to the same flow rises greatly.
  - Velocity profile changes: laminar = parabolic; turbulent = blunt in the center, sharp at the wall → **wall shear strain rate much higher** → wall shear stress can rise many-fold at the same flow rate.
  - Turbulent "friction" = molecular friction (small part) + eddy convection (the big part).
- Clinical hooks (this is why the section exists):
  - **Korotkoff sounds** = jet noise of rushing blood (blood pressure measurement).
  - **Heart murmur** = turbulent noise. **Bruit** = turbulence downstream of a stenosis — a stenosis you can *hear*.
  - Turbulence is strongly implicated in **atherogenesis**; plaques form at turbulent sites in the aorta.
  - Turbulence is partly controllable — medical device design depends on it.

### 1.5 Deceleration as a Generator of Pressure Gradient (p. 8)
- Strip the master equation down (no turbulence, ignore gravity/friction): Density × acceleration = −pressure gradient.
- So **deceleration (negative acceleration) → pressure rises in the direction of flow.**
- The payoff — **how heart valves actually close:**
  - Mitral valve: the inflow jet hits the ventricular wall and breaks up → the stream decelerates → pressure on the ventricular side of the leaflets rises above the atrial side → the net force closes the valve.
  - **Closure happens with no backward flow and no regurgitation.** "Deceleration is the essence, not backward flow."
  - Same principle: aortic valve, vein valves, lymphatic valves.
  - Myth-buster: the **papillary muscles play no role in opening or closing** the valve. They prevent inversion into the atrium during systole.

### 1.6 Generalized Bernoulli's Equation (pp. 9–10)
- Question it answers: given pressure and velocity at one station in a vessel, find them at another.
- Pressure drop from station 0 to station x = kinetic-energy change + height (potential) term + rate of change of kinetic energy in between + **integrated frictional loss**.
- Plain **Bernoulli** is what survives if you delete the last two terms — valid only for steady, frictionless (inviscid) flow. Core trade-off: **pressure rises when flow slows, falls when flow speeds up.**
- Which terms matter depends on vessel size:
  - Aorta / vena cava: frictional loss can be neglected; keep everything else.
  - Small vessels: friction grows. At ≤100 µm, friction is the **predominant** term.
  - Capillaries: pressure drop balances frictional loss **exclusively**.

### 1.7 Analysis of Total Peripheral Flow Resistance (pp. 10–13)
- Apply §1.6 from the aortic valve to the right atrium, average over several heartbeats, and everything cancels except friction:
  > **Systemic arterial pressure = cardiac output × total peripheral resistance**
  > (pressure at aortic valve − pressure at right atrium) = CO × TPR
- TPR is *defined* as integrated frictional loss ÷ cardiac output — the sum of pressure drops along every segment of every pathway.
- **Poiseuille's law** (steady laminar flow in a rigid tube): Q = πd⁴Δp / 128μL, so tube resistance = **128μL / πd⁴**.
  - Resistance ∝ viscosity × length, and ∝ **1/diameter⁴**.
  - **Halve the diameter → 16× the resistance.** Diameter is the most effective control knob there is.
  - That's the arterioles' job: muscular walls change diameter to distribute flow.
  - Vessels in parallel: a generation of N identical vessels has 1/N the resistance of one.
  - Poiseuille resistance is the *minimum* possible for a tube. Turbulence and bifurcations only add.
- **Reynolds number** NR = inertia force ÷ viscous force = (velocity × diameter) ÷ kinematic viscosity.
  - Flow usually turns turbulent above **NR ≈ 2300** (exact value depends on pulse rate and whether flow is rising or falling).
  - Turbulent resistance climbs with the Reynolds number; at NR = 3000, turbulent resistance is **over 2×** the laminar value.
  - Human/dog ascending aorta: peak NR **exceeds 3000** — the biggest vessel lives on the turbulent edge.

### 1.8 Importance of Blood Rheology (pp. 13–14)
- Why viscosity (μ) is not a constant for blood:
  - Blood viscosity depends on: plasma protein concentration, red-cell deformability, cell aggregation tendency.
  - Viscosity **rises** when: shear rate falls, hematocrit rises, temperature falls, cells aggregate or harden.
  - (Full treatment lives in *Mechanical Properties of Living Tissues*, Ch. 3 — Phase 3 of the study plan.)
- Scale change: somewhere in the small arteries/veins, NR falls through 1. In capillaries NR ≈ **10⁻² or less** — inertia is irrelevant; viscosity and pressure run everything.
- **Apparent viscosity** in microvessels: the value of μ that makes Poiseuille's law fit reality, absorbing all cell–wall interactions. It rises when:
  - a. Oversized leukocytes/red cells obstruct capillaries
  - b. Smooth muscle contracts (arterioles, capillary sphincters) — nerves, metabolites, mechanical stimuli
  - c. Leukocytes adhere to the wall; injured endothelium → platelets activate → clotting
  - d. Red cells harden — e.g., **sickle cell disease**

### 1.9 Mechanics of Circulation (p. 14)
- The victory lap: from conservation of mass + momentum plus a little anatomy, the chapter derived valve operation, the pressure–flow relation, and the basis of blood-pressure control and organ perfusion. Everything after this chapter is adding specific physical properties to the same frame.

### 1.10 A Little Bit of History (pp. 14–16)
- **Praxagoras** (3rd c. BC): noticed arteries and veins differ — but concluded arteries contain only *air* (pneuma). Why: in corpses the large arteries are empty. Fahraeus's explanation: after death the small arteries dilate, pressure in the large arteries goes *negative*, and opening the chest sucks air in. One wrong observation stalled the field for ~1,800 years.
- **China got there first on paper:** the *Nei Jing* (attributed to Huang Ti, the Yellow Emperor) states that blood originates from the heart and circulates "like a circle without an end," returning in 50 steps.
- **Harvey (1578–1657)** finally established circulation in the West — by applying conservation of mass (§1.1's point).

### 1.11 Energy Balance Equation (pp. 16–21)
- The longest section: a full derivation of §1.6's equation from the first law of thermodynamics.
- The ledger, in words: rate of work done by pressure at both stations + work by wall stresses + heat in = rate of change of (kinetic + potential + internal) energy, including energy carried in and out by the moving fluid.
- Internal energy rises through **viscous dissipation** — mechanical energy converted to heat (the dissipation function).
- Working simplifications for blood flow: heat input usually negligible; wall work and wall-crossing kinetic energy usually negligible.
- Final product (Eq. 18): the generalized Bernoulli equation, now *derived*, valid for viscous and unsteady flow.
- Practical superpower: it lets you compute **pressure from velocity measurements** — the foundation of pulmonary ventilation theory, and usable anywhere the velocity field can be measured but the pressure field can't.
- **Skim strategy for this section:** the integral bookkeeping (terms 1–10, material derivatives) is the hardest math in the chapter. Own the *statement* of the balance and Eq. 18's meaning; the derivation is reference material.

---

## The three equations that run the chapter

1. **Motion (§1.3):** density × (transient + convective acceleration) = −pressure gradient + viscous stresses + gravity.
2. **Energy (§§1.6/1.11):** pressure drop = Δkinetic + Δheight + Δkinetic-in-between + frictional loss. (Bernoulli = the frictionless special case.)
3. **Resistance (§1.7):** pressure = flow × resistance; for one tube, resistance = 128μL/πd⁴.

## Numbers worth memorizing

| Fact | Value |
|---|---|
| Turbulence threshold (Reynolds number) | ≈ 2300 |
| Peak Reynolds number, human aorta | > 3000 |
| Reynolds number, capillaries | ≈ 10⁻² or less |
| Vessel size where friction takes over | ≤ 100 µm |
| Diameter halved → resistance | × 16 |
| Turbulent vs laminar resistance at NR = 3000 | > 2× |

## Traps the chapter sets (and the Anki deck tests)

- **Pressure vs pressure gradient** — pressure alone moves nothing; the gradient does.
- **Valves are not closed by backflow** — deceleration closes them; papillary muscles don't operate them at all.
- **Bernoulli is not the general law** — it's the frictionless special case; in capillaries it's *only* friction.
- **Viscosity is not constant** — blood is non-Newtonian; "apparent viscosity" is the microvessel patch.
- **Vessel diameter is not fixed** — it depends on pressure, and that feedback can shut down flow entirely (lung apex).

## Problems worth attempting (end of chapter)

- **1.1** Why can you hear turbulent flow but not laminar flow? *(§1.4)*
- **1.5** The Venturi tube, explained two ways. *(§§1.5–1.6)*
- **1.14** Why does resistance depend on the Reynolds number? *(§1.7)*
- **1.16** Using Fig. 1.4:1, why is turbulent resistance higher? *(§1.4)*
- **1.18** The blood-pressure cuff: what are you actually hearing? *(§1.4 — the best clinical payoff in the set)*
- Problems 1.6–1.12 (red-cell mechanics) point ahead to *Mechanical Properties of Living Tissues* — park them for Phase 3/4.
