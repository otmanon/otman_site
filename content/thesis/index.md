+++
title = "PhD Thesis"
+++

### Structured Subspaces for Elastodynamic Simulation, Control and Design

Doctor of Philosophy, Department of Computer Science, University of Toronto, 2026.
Supervised by [Prof. Eitan Grinspun](https://www.dgp.toronto.edu/~eitan/).

{{< button href="thesis.pdf" >}}Download PDF (15 MB){{< /button >}}

#### Abstract

The simulation, control and design of elastodynamic systems at interactive rates requires reduced-order models that are both accurate and fast. This thesis develops methods for constructing low-dimensional subspaces that achieve this by preserving some mathematical structure of the physical system they approximate, such as rotation invariance, force-displacement relationships, and actuation structure. This first-principles based approach yields accurate and generalizable reduced models without relying on expensive training data. We develop this idea across four contributions in the context of computer animation. First, we construct rotation-invariant linear subspaces that remain accurate under large rotational deformations, eliminating the locking artifacts that plague standard linear reduction, and show how a control structure can be layered onto these subspaces to drive secondary soft-tissue motion. Second, we extend these rotation-invariant subspaces to heterogeneous materials with spatially varying stiffness and density. Third, we derive subspaces that optimally represent force distributions rather than displacement fields, enabling compact reduced models for contact, pneumatic, cable, and direct force actuation. Fourth, we show that these structured subspaces make inverse design tractable: given an arbitrary meshed character with no predefined skeleton, we reduce the actuation space to a small set of controls sufficient to produce locomotion, solving for the internal forces that yield a desired motion rather than simulating the response to known forces. Taken together, these contributions demonstrate that physics-informed subspace construction offers a powerful avenue for building reduced models that are fast enough for interactive design and control in computer animation.

#### Chapters

1. Introduction
2. Background
3. Fast Complementary Dynamics via Skinning Eigenmodes
4. Subspace Mixed Finite Elements for Real-Time Heterogeneous Elastodynamics
5. Force-Dual Modes: Subspace Design from Stochastic Forces
6. Actuators à la Mode: Modal Actuations for Soft Body Locomotion
7. Limitations
8. Conclusion
