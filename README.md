# ML_Damped

An end-to-end Python project that compares a physics-informed machine-learning approach with classical damped-oscillator theory. The notebook generates synthetic spring-mass trajectories, trains several regression models on unseen systems, and estimates physical parameters from noisy measurements.

## Overview

The central model describes displacement \(x(t)\) for a mass-spring-damper system:

$\[
m$\ddot{x}$+c$\dot{x}$+kx=0
\$]

The notebook covers:

- Under-damped, critically damped, and over-damped motion
- Synthetic system generation and Gaussian measurement noise
- Dimensionless time and physics-informed feature engineering
- Leakage-safe group-based validation
- Regression model comparison
- Prediction on unseen oscillators
- Permutation-based feature importance
- Nonlinear least-squares parameter estimation
- Comparison of machine-learning and analytical trajectories

All generated data are simulated; the project does not currently use laboratory measurements.

## Quick start

From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib scipy scikit-learn ipykernel jupyter
python -m ipykernel install --user --name ml-damped --display-name "Python (ML Damped)"
jupyter notebook ML_Damped_Oscillator.ipynb
```

Select **Python (ML Damped)** as the notebook kernel. The notebook creates its dataset in memory and requires no external data files.

## Notebook

Open [`ML_Damped_Oscillator.ipynb`](ML_Damped_Oscillator.ipynb).

The main workflow is:

1. Define the analytical damped-oscillator solution.
2. Generate 520 synthetic systems with 60 time samples each.
3. Add measurement noise with standard deviation \(0.001\) m.
4. Create physics-informed features:
   - damping ratio
   - dimensionless time
   - initial displacement
   - normalized initial velocity
5. Split data by `oscillator_id` to prevent trajectory leakage.
6. Compare a mean baseline, Ridge regression, Extra Trees, and HistGradientBoosting.
7. Evaluate the selected model on unseen oscillators.
8. Fit spring stiffness and damping to simulated noisy observations.

## Technologies

- Python and Jupyter Notebook
- NumPy and Pandas
- Matplotlib
- SciPy
- scikit-learn

## Project structure

```text
.
├── ML_Damped_Oscillator.ipynb  # Analysis, experiments, plots, and conclusions
├── README.md                    # Project overview
└── wiki/                        # Repository wiki source pages
```

## Wiki

The project documentation is organized as GitHub Wiki-compatible Markdown:

- [Home](wiki/Home.md)
- [Setup and reproduction](wiki/Setup.md)
- [Methodology](wiki/Methodology.md)
- [Results and interpretation](wiki/Results.md)

## Limitations

- Results use simulated data, not experimental measurements.
- The analytical model assumes linear stiffness, viscous damping, fixed parameters, and no external force.
- Predictions outside the sampled parameter and time ranges are extrapolations.
- The ML surrogate is not physics-constrained and can deviate from exact initial conditions.
- The inverse fit provides point estimates rather than uncertainty intervals.

The analytical solution should be preferred whenever the governing equation and parameters are known. For real-world use, validate the workflow with measurements from a physical spring-mass system and consider uncertainty quantification.

## Reproducibility

The random seed is set to `42`, and systems are split by their oscillator ID rather than by individual rows. This prevents measurements from the same physical system from appearing in both training and test sets.
