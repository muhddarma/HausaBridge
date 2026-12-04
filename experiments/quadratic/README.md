# Quadratic Neural Network Experiment

This directory contains synthetic mathematical
experiments conducted on Day 6 of HausaBridge.

## Objective

Train a small neural network to approximate
y = x² and investigate its generalization
within and outside its training range.

## Files

| File | Description |
|---|---|
| quadratic_training_history.csv | Loss recorded over 500 epochs |
| quadratic_generalization_results.csv | Predictions and errors for 10 unseen inputs |
| quadratic_experiment_summary.csv | Training, interpolation and extrapolation MSE |

## Results

- Training MSE: 0.001415
- Interpolation MSE: 0.000895
- Extrapolation MSE: 15.626312
- Training loss reduction: 99.9918%

## Reproducibility

Source notebook:
[Day 6 Notebook](../../notebooks/06_neural_networks_and_backpropagation.ipynb)

Saved model:
[Model Checkpoint](../../models/quadratic_model.pth)

## Limitations

The evaluation uses a small synthetic dataset
and one training configuration.

These files are educational experimental
artifacts, not Hausa-English translation data.
