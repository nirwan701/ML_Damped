# Setup and reproduction

## Requirements

- Python 3
- NumPy
- Pandas
- Matplotlib
- SciPy
- scikit-learn
- Jupyter Notebook
- IPython

## Local setup

Clone or enter the repository, then run:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib scipy scikit-learn ipykernel jupyter
python -m ipykernel install --user --name ml-damped --display-name "Python (ML Damped)"
jupyter notebook ML_Damped_Oscillator.ipynb
```

Choose **Python (ML Damped)** as the notebook kernel.

## Generated inputs

The notebook generates all data at runtime. No CSV, database, API key, or external laboratory dataset is required.

It uses a NumPy random generator initialized with seed `42`. The generated study contains:

- 520 oscillators
- 60 time samples per oscillator
- 31,200 total observations
- Gaussian measurement noise with standard deviation `0.001` m

## Execution

Run the notebook cells from top to bottom. The notebook prints dataset summaries and displays plots inline.

The most important functions are:

- `oscillator_displacement(t, mass, spring_k, damping_c, x0, v0)`
- `make_oscillator_features(...)`

The first function returns the analytical trajectory. The second builds the feature rows used by the machine-learning surrogate.
