# Models

This page provides a comprehensive overview of all the models supported by the simulation framework. The models are categorized into **Interacting Models** and **Quadratic Models** for clarity.

---

## Interacting Models

### Transverse Ising Model
- **Description**: A prototypical model for quantum phase transitions, involving spin-1/2 particles interacting along a transverse magnetic field.
- **Applications**: Quantum magnetism, critical phenomena.
- **Parameters**: 
  - Magnetic field strength.
  - Coupling constants.

---

### XYZ Model
- **Description**: A generalization of the Heisenberg model with anisotropic coupling in x, y, and z directions.
- **Applications**: Anisotropic spin systems, quantum phase transitions.
- **Parameters**: 
  - Coupling constants for x, y, and z directions.

---

### Heisenberg-Kitaev Model
- **Description**: Combines Heisenberg and Kitaev interactions, modeling exotic spin liquids.
- **Applications**: Quantum spin liquids, topological phases.
- **Parameters**: 
  - Heisenberg interaction strength.
  - Kitaev interaction strength.

---

### Quantum Statistical Mechanics
- **Description**: Models statistical properties of many-body quantum systems.
- **Applications**: Quantum thermodynamics, ergodicity breaking.
- **Parameters**: 
  - Interaction strengths.
  - System size.

---

### Rosenzweig-Porter Model
- **Description**: Interpolates between localized and ergodic phases in random matrix theory.
- **Applications**: Many-body localization, quantum chaos.
- **Parameters**: 
  - Disorder strength.

---

### Ultrametric Model
- **Description**: Represents hierarchical structures in energy landscapes.
- **Applications**: Glassy systems, quantum optimization.
- **Parameters**: 
  - Hierarchical coupling strengths.

---

## Quadratic Models

### FF Model
- **Description**: A free fermion model used as a baseline for more complex systems.
- **Applications**: Quantum transport, benchmarking.
- **Parameters**: 
  - Lattice size.
  - Boundary conditions.

---

### Aubry-André Model
- **Description**: A 1D model exhibiting a localization-delocalization transition due to quasiperiodic potentials.
- **Applications**: Anderson localization, quasicrystals.
- **Parameters**: 
  - Disorder strength.
  - Potential amplitude.

---

### SYK2 Model
- **Description**: A simplified version of the Sachdev-Ye-Kitaev model focusing on quadratic interactions.
- **Applications**: Quantum chaos, holography.
- **Parameters**: 
  - Coupling constants.
  - System size.

---

### Anderson Model
- **Description**: A model of disordered systems showing Anderson localization.
- **Applications**: Electronic properties in disordered media.
- **Parameters**: 
  - Disorder strength.
  - Lattice size.

---

### Power Law Random Bandwidth Model
- **Description**: A long-range interaction model with power-law decaying couplings.
- **Applications**: Quantum criticality, phase transitions.
- **Parameters**: 
  - Power-law exponent.
  - Interaction range.

---

## Summary
This page serves as a reference for configuring and simulating all supported models. For details on parameter configuration, refer to the [INI Configuration](INI-Configuration.md) page.

---

## Footer: Table of Contents

- [Home](Home.md)
- [Models](Models.md)
- [INI Configuration](INI-Configuration.md)
  - [Functionality Commands](INI-Configuration.md#functionality-commands)
  - [Interacting Models](INI-Configuration.md#interacting-models)
  - [Quadratic Models](INI-Configuration.md#quadratic-models)
- [Symmetry Parameters](Symmetry-Parameters.md)
- [Lattice Choice](Lattice-Choice.md)
- [Directory and Weight Loading](Directory-and-Weight-Loading.md)
- [NQS Parameters](NQS-Parameters.md)
