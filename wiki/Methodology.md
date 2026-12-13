# Methodology

## Physical model

The notebook solves the free, linear damped-oscillator equation:

```text
m * x'' + c * x' + k * x = 0
```

Input parameters include mass, spring stiffness, damping coefficient, initial displacement, and initial velocity. The implementation rejects negative time and invalid stiffness, mass, or damping values.

## Damping regimes

The damping ratio determines the trajectory regime:

- **Under-damped:** `zeta < 1`
- **Critically damped:** `zeta = 1`
- **Over-damped:** `zeta > 1`

Synthetic systems are sampled across under-damped and over-damped cases, with a smaller critically damped subset.

## Feature engineering

The model uses:

- damping ratio
- dimensionless time
- initial displacement
- initial velocity divided by natural angular frequency

These features express the problem with variables that are directly tied to the governing physics.

## Leakage-safe validation

Rows from one oscillator share physical parameters and correlated trajectory values. Splitting individual rows would allow the model to see nearby samples from the same system.

The notebook therefore uses `GroupShuffleSplit` with `oscillator_id` as the group:

1. Hold out 20% of systems for testing.
2. Split the remaining systems into training and validation sets.
3. Fit and compare models using only training systems.
4. Evaluate the selected model once on test systems.

## Models

The candidates are:

- Mean baseline
- Ridge regression
- Extra Trees
- Histogram-based gradient boosting

The validation set selects the best candidate. The test set is held out until final evaluation.

## Inverse problem

The inverse section assumes that mass is known and estimates spring stiffness, damping coefficient, initial displacement, and initial velocity from noisy observations. It uses nonlinear least squares with bounded parameter ranges and logarithmic stiffness/damping variables to prevent invalid negative values.
