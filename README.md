Prime-Weighted Observable (PWO)

Relativistic Orbit Laboratory — Schwarzschild Test-Particle Geodesics

Project Type: Independent Mathematical Physics Research
Research Area: Number Theory, Mathematical Physics, General Relativity, Computational Astrophysics
Implementation: HTML, CSS, JavaScript
Status: Ongoing Research — Computational Prototype

---

1. Overview

The Prime-Weighted Observable (PWO) is an independently developed mathematical observable constructed using a weighted series over prime numbers.

This project investigates whether the proposed observable can represent and distinguish radial behaviours of relativistic test-particle trajectories in Schwarzschild spacetime.

The prototype combines a prime-weighted mathematical function with numerical integration of timelike Schwarzschild geodesics. It provides an interactive computational environment for studying the relationship between radial motion and the response of the observable.

The central research question is:

«Can a prime-weighted scalar observable represent and distinguish the radial behaviours of different relativistic test-particle trajectories?»

The project is exploratory and aims to investigate the mathematical and physical usefulness of PWO rather than assume its physical significance in advance.

2. Mathematical Definition

The prime-weighted observable is defined as

[
O_{\alpha,\beta,\lambda}(N)

\exp\left(S_{\alpha,\beta,\lambda}(N)\right),
]

where

[
S_{\alpha,\beta,\lambda}(N)

\sum_{p\in\mathbb P}
\frac{e^{-\lambda p/N}}{p^\beta}
\left[
\ln\left(1+\frac{N}{p}\right)
\right]^\alpha.
]

Here:

- (p) denotes prime numbers.
- (\mathbb P) denotes the set of all prime numbers.
- (N>0) is the dimensionless radial variable.
- (\alpha>0) controls the logarithmic weighting.
- (\beta>1) controls the algebraic prime weighting.
- (\lambda>0) controls exponential damping.

For the Schwarzschild application,

[
N=x=\frac{r}{M},
]

where (r) is the Schwarzschild radial coordinate and (M) is the black-hole mass in geometrized units.

The observable is evaluated computationally through its logarithmic representation:

[
\ln O(N)=S_{\alpha,\beta,\lambda}(N).
]

This avoids unnecessary numerical overflow when the exponential transformation produces large values.

3. Physical Model

The prototype considers a massive test particle moving in a fixed Schwarzschild spacetime.

Using geometrized units,

[
G=c=1,
]

the dimensionless variables are

[
x=\frac{r}{M},
\qquad
s=\frac{\tau}{M},
\qquad
\ell=\frac{L}{M},
]

where (\tau) is proper time and (L) is specific angular momentum in the corresponding geometrized convention.

The radial geodesic equations implemented in the prototype are

[
\frac{dx}{ds}=u,
]

[
\frac{du}{ds}

-\frac{1}{x^2}
+\frac{\ell^2}{x^3}
-\frac{3\ell^2}{x^4}.
]

The azimuthal equation is

[
\frac{d\phi}{ds}=\frac{\ell}{x^2}.
]

The observable is evaluated along the numerical radial trajectory:

[
O(s)=O_{\alpha,\beta,\lambda}(x(s)).
]

This establishes a computational relationship between the radial evolution of a relativistic test particle and the response of the prime-weighted observable.

4. Conserved Energy Diagnostic

For Schwarzschild timelike geodesics, the specific energy is

[
E^2=
\left(1-\frac{2}{x}\right)
\left(
1+u^2+\frac{\ell^2}{x^2}
\right).
]

The exact geodesic conserves this quantity.

The prototype monitors numerical energy conservation using

[
\delta_E(s)=
\frac{E^2(s)-E^2(0)}{E^2(0)}.
]

The maximum absolute relative energy drift provides an independent numerical diagnostic.

It helps assess the reliability of the numerical integration but does not, by itself, establish numerical convergence.

5. Computational Features

The interactive laboratory provides the following capabilities:

A. Observable investigation

- Adjustable (\alpha), (\beta), and (\lambda).
- Adjustable prime-number cutoff.
- Numerical evaluation of the logarithmic observable.
- Radial observable response visualization.
- Prime-cutoff comparison.

B. Relativistic trajectory integration

- Schwarzschild timelike geodesic integration.
- Adjustable initial radius and radial velocity.
- Signed angular momentum.
- Orbital-plane inclination.
- Adjustable proper-time duration.
- Adaptive RK4 step-doubling integration.

C. Representative orbital configurations

The prototype includes predefined initial-condition examples:

1. Stable circular reference orbit.
2. Example with nonzero radial velocity.
3. Bound-orbit candidate.
4. Inward-plunging candidate.
5. Outward-escape candidate.
6. Near-unstable-orbit example.

These classifications are finite-time numerical indicators, not rigorous global classifications of orbital behaviour.

D. Numerical diagnostics

- Relative energy conservation.
- Accepted and rejected integration steps.
- Adaptive integration-step statistics.
- Prime truncation comparisons.
- Local parameter sensitivity.
- Sampled radial monotonicity checks.

E. Visualization

- Interactive three-dimensional coordinate rendering.
- Radial evolution against proper time.
- Logarithmic observable against proper time.
- Relative energy drift.
- Radial velocity evolution.
- Orbit animation and camera controls.

The accretion disk shown in the visualization is illustrative and is not a simulated astrophysical disk.

F. Data export

The application supports:

- CSV trajectory data export.
- Plain-text numerical run summaries.

6. Numerical Methodology

The observable is evaluated using a finite prime sum:

[
S_P(N)=
\sum_{\substack{p\leq P_{\max}\p\text{ prime}}}
\frac{e^{-\lambda p/N}}{p^\beta}
\left[
\ln\left(1+\frac{N}{p}\right)
\right]^\alpha.
]

Here (P_{\max}) denotes the computational prime cutoff.

The trajectory is integrated using classical fourth-order Runge–Kutta with step-doubling error estimation.

At each proposed step, the implementation compares:

- One full RK4 step.
- Two consecutive half RK4 steps.

The two-half-step solution is accepted when the estimated local error satisfies the selected tolerance.

The resulting numerical trajectory is sampled to evaluate the observable.

Important: The current implementation uses the two-half-step solution without Richardson extrapolation. The tolerance-based local error estimate should not be interpreted as a global error guarantee.

7. Mathematical and Computational Research Objectives

The prototype is designed to investigate several questions.

Objective 1 — Mathematical well-definedness

Investigate convergence, positivity, continuity, boundedness and monotonicity of the proposed observable under its admissible parameter conditions.

Objective 2 — Radial representation

Determine how the observable responds to different radial positions and radial evolution patterns.

Objective 3 — Trajectory distinction

Investigate whether PWO can distinguish representative relativistic radial behaviours.

Objective 4 — Numerical reliability

Examine the influence of prime truncation, integration tolerances, numerical precision and parameter variations.

Objective 5 — Mathematical limitations

Identify whether different physical trajectories can produce identical observable histories.

Objective 6 — Future physical applications

Explore whether the mathematical framework can eventually be extended towards more complex relativistic orbital environments.

8. Important Mathematical Limitation

PWO, in its present formulation, is a scalar function of radial position:

[
O=O(r/M).
]

Consequently, it does not independently encode every degree of freedom of a relativistic trajectory.

For example, in Schwarzschild spacetime, reversing the sign of angular momentum,

[
\ell\longrightarrow-\ell,
]

preserves the radial equations because they depend on (\ell^2).

However, it reverses the azimuthal direction.

Therefore, two physically different orbital orientations can produce identical radial histories and identical PWO histories.

This establishes an important distinction:

The present formulation investigates radial representation, not unique reconstruction of complete relativistic trajectories.

9. Scope and Limitations

The current prototype considers:

- Fixed Schwarzschild spacetime.
- Massive test particles.
- Timelike geodesic motion.
- Radial dependence of the prime-weighted observable.
- Finite numerical prime summation.

It does not currently implement:

- Kerr spacetime.
- Accretion-disk hydrodynamics.
- Magnetohydrodynamics (MHD).
- Radiation pressure.
- Magnetic interactions.
- Gravitational backreaction.
- Planet–disk interactions.
- Relativistic ray tracing.

The displayed three-dimensional environment is a coordinate visualization rather than a physical simulation of a black-hole accretion disk.

The prototype should therefore be interpreted as a mathematical and computational investigation, not a complete astrophysical simulation.

10. Running the Project

The project is implemented as a standalone HTML application.

Requirements:

- A modern web browser.
- No external JavaScript libraries.
- No server or database.
- No internet connection required after obtaining the HTML file.

Instructions:

1. Save the application as "index.html".
2. Open the file in a modern browser.
3. Adjust the observable parameters and initial orbital conditions.
4. Select a representative orbital configuration or enter custom initial data.
5. Select Run Experiment.
6. Examine the trajectory, observable and numerical diagnostics.
7. Export the numerical data or run summary when required.

11. Suggested Future Research Directions

Potential extensions include:

1. Developing rigorous prime-tail error bounds for finite computational truncations.
2. Establishing parameter-dependent asymptotic behaviour of PWO.
3. Investigating the injectivity and identifiability properties of the observable.
4. Exploring extensions incorporating radial velocity and angular momentum.
5. Investigating PWO along Kerr geodesics.
6. Studying whether the observable can provide useful mathematical descriptors for orbital stability and transitions.
7. Exploring applications to more realistic black-hole environments, including accretion-disk dynamics.

These are proposed research directions, not established capabilities of the current prototype.

12. Scientific Integrity

This project is an ongoing independent research investigation.

Its numerical results should be distinguished from analytical theorems, and its mathematical interpretations should be distinguished from established physical predictions.

The existence of a convergent and well-defined mathematical observable does not automatically establish that it represents a new physical observable in general relativity.

Its scientific usefulness must be assessed through mathematical analysis, comparison with established physical quantities, numerical verification and, ultimately, a clearly justified physical interpretation.

13. Research Status

Current stage: Mathematical formulation and computational prototyping.

Primary objective: Investigating the representational capabilities and mathematical properties of the Prime-Weighted Observable along Schwarzschild relativistic test-particle trajectories.

Long-term vision: Exploring whether prime-weighted mathematical structures can provide useful new descriptors for studying relativistic orbital behaviour.

---

Prime-Weighted Observable (PWO) — Relativistic Orbit Laboratory
An ongoing independent mathematical physics research project.
