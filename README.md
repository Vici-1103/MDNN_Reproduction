# MDNN Reproduction

This repository is a lightweight PyTorch-oriented reproduction scaffold for the paper "Modular Diffractive Neural Networks Using Cascaded Metasurfaces."

The goal is to build a simplified algorithmic version of the paper's modular diffractive neural network (MDNN) idea:

- differentiable optical propagation,
- trainable phase masks,
- task-dependent module paths,
- multi-task training across independent and cascaded module configurations.

The initial implementation intentionally contains only project structure and documentation. Heavy optical simulation, data loading, model logic, and training code will be added incrementally.

## Planned Stages

1. Single D2NN baseline
   - Implement one trainable phase-mask diffractive neural network.
   - Validate differentiable propagation and detector-region classification on a small dataset subset.

2. Two independent modules
   - Add Module A and Module B as separate trainable phase-mask modules.
   - Train `A_LCP` for letter classification.
   - Train `B_LCP` for fashion classification.

3. A-to-B digit classification
   - Add cascaded propagation through `A_RCP -> B_RCP`.
   - Train the cascaded path for digit classification.

4. B-to-A imaging
   - Add the reverse cascaded path `B_RCP -> A_RCP`.
   - Train the path to reconstruct input images at the output plane.

5. Four-task joint training
   - Train letter classification, fashion classification, digit classification, and imaging together.
   - Combine task-specific losses into a single joint objective.

6. Optional spin-decoupled constraint
   - Add a physical coupling constraint between LCP and RCP phase responses.
   - Explore parameterizations inspired by spin-decoupled metasurface design.

## Repository Layout

```text
data/      Dataset utilities and lightweight dataset notes.
optics/    Differentiable propagation and optical field helpers.
models/    Phase masks, modules, and MDNN model definitions.
train/     Training entry points and trainer utilities.
eval/      Evaluation scripts and metrics.
configs/   Experiment configuration files.
tests/     Smoke tests and unit tests.
Paper/     Source paper used as the reproduction reference.
```

## Current Status

The repository currently contains only the scaffold needed for future implementation work.
