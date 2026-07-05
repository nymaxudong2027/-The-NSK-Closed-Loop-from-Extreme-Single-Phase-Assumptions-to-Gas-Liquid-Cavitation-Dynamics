A Unified Diffuse-Interface Framework for Extreme
Cavitation Dynamics: Transitioning from Classical
Navier-Stokes to the Isothermal
Navier-Stokes-Korteweg (NSK) System
Xudong Ma ∗
April 19, 2026
Abstract
Classical fluid mechanics typically bifurcates the study of matter into aerodynamics (highly
compressible, governed by thermodynamic state equations) and liquid fluid dynamics (incom-
pressible, governed by kinematic divergence constraints). However, in regions experiencing
extreme dynamic pressure gradients—such as submarine wake cavitation—this bifurcation
leads to severe mathematical singularities and physical distortions. Isolating pure gas or pure
liquid assumptions in these scenarios inevitably fails. This theoretical note outlines a ther-
modynamically consistent unified diffuse-interface framework: the Navier-Stokes-Korteweg
(NSK) closed-loop system. By introducing non-local thermodynamics and capillary stress
tensors derived from first principles, this framework simultaneously captures the compress-
ibility of gases, the macroscopic volumetric rigidity of liquids, and the spontaneous topo-
logical evolution of phase-transition interfaces without requiring artificial interface-tracking
heuristics.
1 The Breakdown of Classical Paradigms in Extreme Multi-
phase Flows
In conventional fluid dynamics, governing equations are strictly tailored to the phase state of
the medium.
For pure compressible gas flows (aerodynamics), the system relies on the standard
continuity equation ∂ t ρ+∇·(ρu) = 0, the compressible Navier-Stokes momentum equation, and
an ideal gas equation of state p = ρRT. While effective for rarefied systems, this paradigm fails
fundamentally in condensed liquid phases due to the neglect of strong intermolecular repulsive
potentials.
Conversely, for pure liquid flows (hydrodynamics), the fluid is assumed strictly incom-
pressible, yielding the divergence-free kinematic constraint ∇·u = 0. The momentum equation
degenerates, and the thermodynamic pressure is entirely replaced by a mechanical pressure
scalar field, inherently determined by the elliptic Pressure Poisson Equation:
∇ 2 p = −ρ∇ · (u · ∇u) + ρ∇ · f (1)
The Critical Flaw: The incompressible framework completely severs the fundamental link
between pressure and the thermodynamic state. When extreme velocity gradients occur in a
∗ Independent Researcher. Corresponding email: [Please insert your email here]
1
submarine wake, the source term in the Poisson equation forces the mechanical pressure to
unphysical negative infinity. The classical framework faces a complete mathematical collapse
upon encountering cavitation (phase transition) and must be superseded.
2 The Unified Navier-Stokes-Korteweg (NSK) Framework
To describe the entire lifecycle of wake cavitation without mathematical singularities, we must
abandon artificial sharp-interface assumptions and mechanical pressure. Instead, we adopt the
non-monotonic diffuse-interface theory from statistical physics, constructing the Navier-Stokes-
Korteweg (NSK) closed-loop framework under an isothermal assumption.
In this unified framework, the local density ρ(x,t) serves as the continuous global order
parameter bridging the liquid and vapor phases.
2.1 Unified Mass Conservation
The unified density field evolves strictly according to the compressible continuity equation:
∂ρ
∂t
+ ∇ · (ρu) = 0 (2)
When localized extreme expansion occurs in a submarine wake (positive divergence), this equa-
tion autonomously computes a rapid density plummet, naturally facilitating the phase transition
from liquid-level to vapor-level densities.
2.2 Unified Cauchy-Momentum Equation and the Korteweg Tensor
The core of the phase-transition dynamics is governed by the generalized momentum equation:
ρ
? ∂u
∂t
+ (u · ∇)u
?
= −∇p + ∇ · τ + ∇ · Π + ρf (3)
where τ is the standard viscous stress tensor. The crucial distinction lies in the introduction of
the Korteweg capillary stress tensor Π.
From the perspective of first principles, Π is not an empirical source term but is rigorously
derived from variational calculus based on the non-local Ginzburg-Landau free energy functional:
F =
Z
V
?
f 0 (ρ,T) +
1
2 κ|∇ρ|
2
?
dV (4)
To ensure thermodynamic consistency and entropy production inequality (Clausius-Duhem), the
capillary tensor must take the form:
Π =
?
κρ∇ 2 ρ +
1
2 κ|∇ρ|
2
?
I − κ∇ρ ⊗ ∇ρ (5)
where κ is the capillary surface energy coefficient, and I is the identity tensor. In the pure
bulk phases (water or steam), ∇ρ ≈ 0, and Π naturally vanishes. However, at the phase-
transition interface (the cavitation bubble boundary), the extreme density gradient activates
this tensor, providing the formidable localized surface tension required to regularize the interface
and encapsulate the cavitating gas.
2
2.3 Non-Monotonic Thermodynamic Closure (van der Waals Equation)
To complete the system, the classical mechanical pressure must be replaced by a non-monotonic
thermodynamic equation of state (EoS) capable of capturing subcritical phase transitions, such
as the van der Waals EoS:
p =
ρRT
1 − bρ
− aρ 2 (6)
Under isothermal conditions (T = const), this EoS naturally embeds the physics of both phases.
In the spinodal region (∂p/∂ρ < 0), the fluid becomes thermodynamically unstable, driving
spontaneous phase separation (cavitation).
The Mechanism of Self-Consistency: The negative compressibility of the van der Waals
EoS acts as a destabilizing force (creating the phase boundary), while the Korteweg stress tensor
(Π) provides an energy penalty for high-frequency spatial gradients (stabilizing the interface).
This push-pull mechanism fundamentally eradicates the divergent singularities inherent in classi-
cal incompressible Navier-Stokes equations, ensuring a mathematically well-posed and physically
continuous evolution of the multiphase system.
3 Conclusion
The NSK framework eliminates the disjointed reliance on separate pure-gas and pure-liquid
assumptions. By coupling the van der Waals non-local thermodynamics directly into the con-
tinuum momentum equation via the Korteweg tensor, we establish a rigorous, self-regulating
numerical and physical closed-loop. This framework is not merely a combination of equations,
but a fundamental regularization necessary for simulating extreme topological variations in
modern multiphase fluid dynamics, particularly in the study of high-speed submarine cavitation
wakes.
