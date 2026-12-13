# Results and interpretation

## How to evaluate results

The final test metrics include:

- Mean absolute error
- Root mean squared error
- R-squared

The notebook compares the ML prediction with both the measured displacement and the known analytical trajectory.

## Available diagnostic views

- Example trajectories from multiple damping regimes
- Parameter distributions
- Model prediction versus measured displacement
- Residual distribution and time dependence
- Performance by damping regime
- Permutation feature importance
- ML versus analytical trajectories for a new oscillator
- Recovered versus true parameters in the inverse problem

## Scientific interpretation

The supervised model can learn a surrogate relationship from synthetic trajectories. Group-based splitting makes the test meaningful for previously unseen physical systems, while permutation importance identifies which features most affect test error.

The inverse fitting workflow demonstrates that nonlinear least squares can recover parameters when the governing model matches the observations.

## Known limitations

1. **No experimental validation:** data are simulated.
2. **Finite range:** predictions outside the training parameter and time ranges may be unreliable.
3. **Idealized physics:** the model assumes linear stiffness and viscous damping.
4. **No disturbance model:** real sensors and supports introduce additional sources of error.
5. **No physics constraints:** the ML surrogate can miss exact conditions such as `x(0) = x0`.
6. **Point estimates:** the inverse fit does not report uncertainty intervals.

## Recommended follow-up

- Add a real spring-mass dataset.
- Quantify measurement uncertainty.
- Add bootstrap or Bayesian inverse-fit intervals.
- Compare additional parameter ranges and extrapolation settings.
- Test nonlinear damping and stiffness terms.
- Introduce train/calibration/test data for experimental validation.
