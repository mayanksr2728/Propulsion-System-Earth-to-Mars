# **Theory Stack** for Hybrid-Propulsion **Onboard Autonomy**: Theorems and Formulations

The required theory splits into five formal layers: hybrid optimal control for mode selection, Markov-jump and chance-constrained formulations for robustness, Lyapunov/barrier-function machinery for safety, observer-based FDI theory, and reachability plus runtime-assurance verification. Each layer has explicit theorems and formulas in the literature; the integration of all five for a chemical/electric Earth–Mars vehicle is not yet formalized anywhere in this corpus.

## Hybrid Optimal Control and Mode Selection

The governing formulation is hybrid optimal control, where the problem is defined by an objective function, continuous and discrete states and controls, and discrete and continuous dynamics (Morante et al., 2021). For multimode propulsion, indirect formulations with automatic mode selection solve minimum-fuel transfers in polar coordinates and Modified Equinoctial Elements with perturbations, and propellant-constrained minimum-time problems via a penalty function approach (Cline et al., 2024), with an interior-point constraint formulation also provided (Cline et al., 2024). The SCP alternative extends dynamical linearization with sparse automatic differentiation and adds constraint formulations enforcing a single active propulsion mode per time step and limiting total mode count (Yarndley, 2025), demonstrated on a 20-mode SPT-140 Hall thruster and an Earth–Mars low-thrust-plus-solar-sail transfer (Yarndley, 2025).

- **Chebyshev–Gauss–Lobatto discretization** with orthogonal polynomial force approximation replaces state integration by Picard iteration (Li et al., 2025).
- **Picard iteration formulas** for velocity and position decouple states across steps, shrinking the optimization variable set to controls and phase times (Li et al., 2025).
- **Penalty coefficients on terminal constraints** encode orbit-redecision principles in the joint convex replanning problem (Li et al., 2025).

## Robustness: Markov Jump, Chance Constraints, and Covariance

Missed-thrust events are modeled through the Markov Jump System framework, with maneuver execution and linearization errors as bounded multiplicative noise, yielding a linear time-varying periodic Markov jump system for which Lyapunov-like mean-square stability and periodic set invariance conditions are derived (Shrivastava & Oguri, 2026). An LMI-based synthesis then designs a periodic, mode-dependent mean-square stable feedback policy respecting path constraints with probability one (Shrivastava & Oguri, 2026).

Chance-constrained control provides the probabilistic-safety layer: it minimizes a probabilistic cost under probabilistic constraints at a user-defined confidence level (Oguri, 2024). The convexification rests on three lemmas - Boole's inequality for the union bound (Oguri, 2024), the normal-quantile bound for linear chance constraints (Oguri, 2024), and the chi-squared quantile bound for norm constraints (Oguri, 2024) - plus a bound on the norm-quantile of a Gaussian control vector (Oguri, 2024). For low-thrust design, a covariance-variable formulation is computationally cheaper than factorized covariance and tracks mass change at both the acceleration and disturbance-intensity levels (Babapour & Taheri, 2026).

## Safety: Lyapunov, Barrier Functions, and Fault-Tolerant CBFs

Fault-tolerant control barrier functions (FT-CBFs) maintain a set of state estimators per fault pattern and add CBF constraints to guarantee safety under sensor faults (Zhang et al., 2025). Joint safety and stability comes from integrating FT-CBFs with control Lyapunov functions (Zhang et al., 2025), and redundancy-based high-order CBFs cover actuator failures (Zhang et al., 2025). Feasibility of the CBF constraints is certified via a sum-of-squares/Positivstellensatz condition (Zhang et al., 2025), with sufficient conditions for the estimator-selection policy given as Theorems 5 and 6 (Zhang et al., 2025).

A CLF-based FDIR formulation uses the instability metric V = T − Q·D, where T is accumulated stress, Q detection reliability, and D decision capability, with stability guaranteed if and only if V < 0 and recovery actions from u* = argmin_u V(x,u) (Kretski, 2026). For MPC-based fault tolerance, recursive feasibility and closed-loop asymptotic stability are proven via terminal ingredients and class-K∞ bounds (Stöckner et al., 2025).

## FDI Theory: Unknown-Input Observers and Active Estimation

Robust FDI for thruster faults uses Nonlinear Unknown Input Observers designed via LMIs that maximize the admissible Lipschitz constant while satisfying an L2 gain bound (Fónod et al., 2015), with the proof built on a quadratic Lyapunov function, the Zhou–Khargonekar inequality, and Schur complement reformulation (Fónod et al., 2015). A bank of NUIOs performs first-stage isolation, an EKF estimates torque-bias directions, and explicit rules complete unambiguous isolation (Fónod et al., 2015).

Active fault estimation formalizes the problem as belief-space planning: a conservative α-safe set is defined via a Chebyshev-type bound (Ragan et al., 2024), Theorem 3 establishes problem-reformulation equivalence (Ragan et al., 2024), and Theorem 4 proves s-FEAST converges to optimal policies at rate O(log N/N) (Ragan et al., 2024). The thesis formalizes both capabilities as sequential decision problems with provable convergence (Ragan, 2025).

## Reachability and Runtime Assurance

Reachable sets are the set of all reachable states from an initial condition over a horizon under constraints and disturbances (Bowerfind & Taheri, 2024). Zonotope-based reachability approximates nonlinear dynamics via Taylor expansions and a state-dependent coefficient parameterization, with bisection on the highest-contribution generator to control conservativeness (Patel & Subbarao, 2026). A sampling-based alternative exploits the connection between minimum-time trajectories and the reachable-set boundary via primer vector theory (Bowerfind & Taheri, 2024), and the dual maximum-initial-mass formulation reduces reachability to a scalar optimization per target (Acciarini et al., 2026).

Runtime assurance filters unsafe inputs from a primary controller and decouples safety from other objectives (Krueger & Feeney, 2026), with the Simplex boundary wrapping any learning-enabled planner (Krueger & Feeney, 2026). The AMPLE-GNC shield uses nine linear-temporal-logic invariants whose predictor soundness is machine-checked by Kind 2 (Shojaei, 2026), and a split-conformal recovery-deadline certificate reconciles safety with recovery, keeping the controller 94.5% autonomous (Shojaei, 2026). Dependability theory supplies the fault/error/failure vocabulary and distributed real-time principles supply deterministic communication and temporal consistency (Whitcombe et al., 2026).

## Theory-to-Formula Map

| Theory Piece | Key Formula / Theorem | Source |
| :--- | :--- | :--- |
| Hybrid optimal control | Objective + continuous/discrete state-control tuple | (Morante et al., 2021) |
| Mode selection | Single-active-mode path constraint | (Yarndley, 2025) |
| Markov jump stability | Mean-square Lyapunov + periodic set invariance | (Shrivastava & Oguri, 2026) |
| Chance constraint | Boole + normal/χ² quantile bounds | (Oguri, 2024) |
| FT-CBF safety | SOS/Positivstellensatz feasibility | (Zhang et al., 2025) |
| CLF-FDIR | V = T − Q·D, stable iff V < 0 | (Kretski, 2026) |
| NUIO design | LMI maximizing Lipschitz constant under L2 bound | (Fónod et al., 2015) |
| Active FDI | Theorem 4: O(log N/N) convergence | (Ragan et al., 2024) |
| Reachability | Zonotope SDC expansion + generator bisection | (Patel & Subbarao, 2026) |
| RTA | Nine LTL invariants, Kind-2-checked | (Shojaei, 2026) |

**Figure 1:** Mapping of each required theory piece to its governing formula or theorem and source

## Where Theory Is Missing

- **No theorem** couples mode-selection optimality to fault-diagnosis convergence in a single formulation; the hybrid optimal control and active-FDI literatures are formally disjoint (Cline et al., 2024; Ragan et al., 2024).
- **No MMH/NTO-specific** dynamics or fault model appears; the closest propulsion-fault theory is thruster-cluster NUIO/EKF (Fónod et al., 2015).
- **No formal guarantee** links power-fault detection to propulsion-mode reselection; the CLF-FDIR metric is generic (Kretski, 2026).
- **No flight-validated** verification theorem exists; HELIOS-Mesh remains unvalidated for flight (Krueger & Feeney, 2026), and the reachability surrogates are preliminary-design tools (Acciarini et al., 2026).

*These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent.*

## References

Acciarini, G., Izzo, D., & Zhang, Z. (2026). Reachability for Low-Thrust Trajectories via Maximum Initial Mass. *arXiv, abs/2605.23770*, 1-11. https://doi.org/10.48550/arxiv.2605.23770

Babapour, M., & Taheri, E. (2026). Robust Spacecraft Low-Thrust Trajectory Design: A Chance-Constrained Covariance-Steering Approach. *arXiv*. https://doi.org/10.48550/arxiv.2601.17629

Bowerfind, S. R., & Taheri, E. (2024). Rapid Approximation of Low-Thrust Spacecraft Reachable Sets within Complex Two-Body and Cislunar Dynamics. *Aerospace, 11*, 380. https://doi.org/10.3390/aerospace11050380

Cline, B. C., Pascarella, A., Woollands, R. M., & Rovey, J. L. (2024). Indirect optimal control techniques for multimode propulsion mission design. *Acta Astronautica, 223*, 759-776. https://doi.org/10.1016/j.actaastro.2024.07.020

Fónod, R., Henry, D., Charbonnel, C., Bornschlegl, E., Losa, D., & Bennani, S. (2015). Robust FDI for fault-tolerant thrust allocation with application to spacecraft rendezvous. *Control Engineering Practice, 42*, 12-27. https://doi.org/10.1016/j.conengprac.2015.05.004

Kretski, D. (2026). ORAC-NT v5.x: Optimal and Stable FDIR Architecture for Autonomous Spacecraft and Critical Systems. *Zenodo (CERN European Organization for Nuclear Research)*. https://doi.org/10.5281/zenodo.18926267

Krueger, M., & Feeney, D. (2026). HELIOS-Mesh: A Deterministic Hierarchical Execution-Limiting Operator Supervision Architecture for Launch Vehicles and Crewed Mars Transit Integrating Spiral-Time Signal Operators, Runtime Assurance, and Fault-Contained Avionics Without Replacing Certified Control. https://doi.org/10.13140/rg.2.2.12281.02406

Li, K., Ran, G., Guo, Y., Park, J. H., & Zhang, Y. (2025). Joint Trajectory Replanning for Mars Ascent Vehicle Under Propulsion System Faults: A Suboptimal Learning-Based Warm-Start Approach. *IEEE Transactions on Neural Networks and Learning Systems, 36*, 20302-20314. https://doi.org/10.1109/tnnls.2025.3598120

Morante, D., Sanjurjo-Rivo, M., & Soler, M. (2021). A Survey on Low-Thrust Trajectory Optimization Approaches. *Aerospace, 8*, 88. https://doi.org/10.3390/aerospace8030088

Oguri, K. (2024). Chance-Constrained Control for Safe Spacecraft Autonomy: Convex Programming Approach. *Proceedings of the American Control Conference*, 2318-2324. https://doi.org/10.23919/acc60939.2024.10645008

Patel, J., & Subbarao, K. (2026). Set-Based Reachability for Low-Thrust Spacecraft in Two-Body and Cislunar Dynamical Systems. *arXiv, abs/2601.17155*. https://doi.org/10.48550/arxiv.2601.17155

Ragan, J., Rivière, B., Hadaegh, F. Y., & Chung, S. (2024). Online tree-based planning for active spacecraft fault estimation and collision avoidance. *Science Robotics, 9*, eadn4722-eadn4722. https://doi.org/10.1126/scirobotics.adn4722

Ragan, J. (2025). Planning for an Uncertain Future: Tree-Based Methods for Real-Time Fault Estimation, Collision Avoidance, and Multi-Agent Reconfiguration. *Caltech Library*. https://doi.org/10.7907/ptpk-d504

Shojaei, A. (2026). Reliability-Asymmetric Spacecraft Autonomy: Co-Designing a Capable Learned GNC Stack with a Verified, Adaptation-Aware Runtime Shield. *arXiv, abs/2606.25366*. https://doi.org/10.48550/arxiv.2606.25366

Shrivastava, S., & Oguri, K. (2026). Robust Halo Orbit Stationkeeping Under Missed Thrust Events and Maneuver Execution Errors. *arXiv*. https://doi.org/10.48550/arxiv.2610.12906

Stöckner, R., Roque, P., Charitidou, M., & Dimarogonas, D. V. (2025). Fault-tolerant Model Predictive Control for Spacecraft. *IEEE Conference on Decision and Control (CDC)*, 5527-5532. https://doi.org/10.1109/cdc57313.2025.11312197

Whitcombe, N., Halvern, C., Sutterfield, D., Carrow, M., Ridgely, E., Winslow, T., & Bellmere, A. (2026). RESILIENT DISTRIBUTED AVIONICS ARCHITECTURES FOR AUTONOMOUS SMALL SPACECRAFT OPERATING UNDER INTERMITTENT FAULT CONDITIONS. *Zenodo (CERN European Organization for Nuclear Research)*. https://doi.org/10.5281/zenodo.22694193

Yarndley, J. (2025). Sequential Convex Programming for Multimode Spacecraft Trajectory Optimization. *arXiv, abs/2511.19505*. https://doi.org/10.48550/arxiv.2511.19505

Zhang, H., Li, Z., & Clark, A. J. (2025). Safe Control for Nonlinear Systems Under Faults and Attacks via Control Barrier Functions. *IEEE Transactions on Automatic Control, 70*, 7334-7349. https://doi.org/10.1109/tac.2025.3571338
