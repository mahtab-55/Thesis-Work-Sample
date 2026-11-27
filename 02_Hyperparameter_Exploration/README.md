# Hyperparameter Exploration

This folder contains the preliminary hyperparameter exploration workflow for the ANN model.

The Grid Search notebook investigates different ANN architectures, activation functions, dropout rates, L2 regularization values, and input/output scaling methods.

A maximum of 200 randomly sampled configurations are trained and evaluated using MAE, MSE, and R².

**Programming Language:** Python  
**Development Environment:** Jupyter Notebook  
**Deep Learning Framework:** TensorFlow / Keras

## Files

- `Grid_Search.ipynb`: Hyperparameter exploration and model evaluation workflow.
- `saved_energy_models/`: Trained ANN models generated during the search.
- `gridsearch_results_energy.csv`: Hyperparameter configurations and their evaluation results.
