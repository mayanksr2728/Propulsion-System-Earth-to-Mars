# Autonomous Dual-Mode Propulsion: Project Roadmap

*Draft of 31 December 2026*

## Goal and Scope

**Research question:** Under injected propulsion and power faults on an Earth-Mars transfer, does onboard mode-selection replanning with a runtime safety shield complete more missions than a fixed plan or rule-based switching, without more safety violations?

- **In scope:** Heliocentric cruise simulation, chemical (MMH/NTO) and xenon electric propulsion, fault detection, replanning, shield, Monte Carlo evaluation.
- **Out of scope for version 1:** Launch, Mars landing, hardware, 3D visualisation, reinforcement learning, physics-informed ML.
- **Claim limit:** Results will be simulation evidence only. They will not show that the system is flight-ready.

## System Design

| Module | Job | Version 1 Method |
| :--- | :--- | :--- |
| Plant | True spacecraft motion, mass and power | Two-body Sun dynamics with thrust |
| Sensors | Noisy measurements of thrust, power, pressure and state | Gaussian noise and bias |
| Detector | Decide whether and what has failed | Thresholds, then a residual filter |
| Planner | Choose mode and recompute trajectory | Sequential convex programming |
| Shield | Reject unsafe commands | Explicit rules checked at every command |
| Fallback | Act when the planner fails | Predefined safe hold or last valid plan |

**Core equations:**

- Acceleration: $a = -\mu r / |r|^3 + T / m$
- Mass flow: $dm/dt = -T / (I_{sp} \cdot g_0)$
- Electric thrust limit: $T = 2\eta P / (g_0 \cdot I_{sp})$, where available solar power $P$ falls roughly with the square of distance from the Sun.

## Starting Assumptions

These are placeholders to replace with cited values in Phase 0.

| Parameter | Placeholder |
| :--- | :--- |
| Spacecraft wet mass | 1,000 kg |
| Solar array power at 1 AU | 5 kW |
| Chemical engine | 400 N, $I_{sp}$ about 318 s |
| Electric thruster | Hall, about 1.5 kW, $I_{sp}$ about 1,600 s |
| Fault types | Chemical thrust loss, electric thrust loss, power drop, propellant leak |

## Timeline

Two major milestones: a working baseline simulator by the end of February 2027, and an end-to-end fault recovery prototype by the end of May 2027.

| Phase | When | Deliverable | Gate to Pass |
| :--- | :--- | :--- | :--- |
| 0. Freeze scope | Early Jan 2027 | Assumption sheet with sources | Every parameter has a source or is labelled assumed |
| 1. Literature and basics | Jan 2027, then ongoing | Evidence table | Key papers read in full |
| 2. Baseline trajectory | Jan-Feb 2027 | Milestone 1 (end Feb): Earth-Mars simulator | Published case reproduced |
| 3. Faults and detection | Mar 2027 | Fault injector and detector | False alarm and miss rates measured |
| 4. Replanning | Apr 2027 | Mode-selecting planner | Recovers at least one fault a fixed plan cannot |
| 5. Safety shield | May 2027 | Milestone 2 (end May): end-to-end prototype with shield | Passes violation and over-blocking tests |
| 6. Experiments | Jun-Jul 2027 | Frozen results | All runs repeatable from seeds |
| 7. Writing | Aug-Sep 2027 | Paper draft and code | Claims traced to results |

## Presentations

| Aspect | February 2027 | May 2027 |
| :--- | :--- | :--- |
| Message | The problem is real and our baseline works | The system recovers from injected faults |
| Show | Gap, research question, system design, key papers, assumptions | Fault detection, mode switching, shield behaviour |
| Demo | Simulated Earth-Mars trajectory | Same fault with fixed plan and with replanning |
| Evidence | Baseline compared with the published case | Early comparison runs, labelled preliminary |
| State openly | No fault handling yet | Full experiments are still to come |

Freeze each demo one week before presenting, and keep a recorded run as backup.

## Phase Details

### Phase 0: Freeze Scope

- Choose spacecraft class, departure window, arrival condition and fault list.
- Define mission success numerically, for example position and velocity error at Mars, propellant reserve and latest arrival date.
- Assign team roles: dynamics, detection, planning, safety and evaluation.

### Phase 1: Literature and Basics

- Learn orbital mechanics, the rocket equation, numerical integration, then optimisation.
- Log each paper's method, evidence level, parameters and limits. Check every DOI.
- Search again for onboard mode selection used as fault recovery. This decides the novelty claim.

### Phase 2: Baseline Trajectory

- Set up Python with NumPy, SciPy and CVXPY. Take planet positions from JPL Horizons or SPICE.
- Build in order: coasting orbit, impulsive transfer, low-thrust arc, then combined modes.
- Cross-check propagation against GMAT.
- Use Yarndley (2025) as the candidate reference case. It also involves a solar sail, so confirm that a chemical-electric case can be isolated.

### Phase 3: Faults and Detection

- Give each fault an onset time, size and duration. Include faults during and outside burns.
- Check which faults are observable with the chosen sensors.
- Start with thresholds. Add learned detection only if thresholds fail in a measurable way.

### Phase 4: Replanning

- Compare chemical, electric, coast and mixed schedules after each confirmed fault.
- Set a solve-time limit and define what happens when no feasible solution exists.
- Test with perfect fault knowledge first, then with the real detector.

### Phase 5: Safety Shield

- Rules: propellant reserve, power budget, throttle limits, no firing of a failed thruster, pointing and burn duration.
- Test each rule with a command designed to break it.
- Measure how often the shield blocks a recovery that would have worked.

### Phase 6: Experiments

| Controller | Purpose |
| :--- | :--- |
| Fixed plan | Lowest baseline |
| Rule-based switching | Practical baseline |
| Replanning without shield | Effect of replanning |
| Replanning with shield | Proposed system |
| Replanning with perfect fault knowledge | Cost of detection error |

Run the same random seeds for every controller. Start with 500 runs per fault condition, report 95% confidence intervals, and include fault sizes not used in tuning.

**Metrics:** Mission success, safety violations, propellant remaining, arrival delay, solve time, detection delay, false alarms, shield interventions.

### Phase 7: Writing

- Report failures and limits alongside successes.
- Release configuration files and seeds so others can repeat the runs.

## Risks and Fallbacks

| Risk | Fallback |
| :--- | :--- |
| Optimiser does not converge | Use a small library of precomputed recovery plans |
| Reference case cannot be reproduced | Choose a simpler published transfer |
| Mode switching shows no benefit | Report it, and map which faults or missions would benefit |
| Time runs short | Drop learned detection and keep thresholds |
| Similar work already exists | Reposition as a reproducible benchmark |

## First Tasks

1. Confirm the propellant choice and spacecraft class.
2. Start the assumption sheet.
3. Run the Consensus prompts and fill the evidence table.
4. Simulate one Earth orbit around the Sun and check that energy is conserved.
