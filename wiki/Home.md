# ML Damped

This wiki documents the **ML Damped** project: a computational study of damped spring-mass motion using synthetic data, supervised regression, and nonlinear least-squares parameter estimation.

## Pages

- [Setup and reproduction](Setup.md)
- [Methodology](Methodology.md)
- [Results and interpretation](Results.md)

## Project goal

The main goal is to determine whether a machine-learning model can predict displacement for a spring-mass system that was not used during training. A secondary goal is to recover spring stiffness and damping parameters from noisy simulated observations.

## Physical model

The system follows:

```text
m * x'' + c * x' + k * x = 0
```

where `m` is mass, `c` is damping, `k` is spring stiffness, `x` is displacement, and derivatives are with respect to time.

The damping ratio is:

```text
zeta = c / (2 * sqrt(m * k))
```

## Notebook summary

The notebook:

1. Implements the analytical displacement solution.
2. Generates synthetic trajectories.
3. Compares damping regimes.
4. Builds physics-informed features.
5. Prevents cross-system data leakage.
6. Compares regression models.
7. Evaluates predictions on unseen systems.
8. Fits unknown parameters from measurements.

## Important data note

Every trajectory is synthetic. The data are useful for demonstrating the modeling workflow, but the project does not claim that the results have been validated against real experimental measurements.
