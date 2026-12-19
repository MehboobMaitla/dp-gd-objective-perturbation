# Differential Privacy of Finite-Step Gradient Descent on Perturbed Objectives

A small Google Colab project on objective perturbation, inspired by the work of Prof. Raman Arora (Johns Hopkins University), including "Differential Privacy of Gradient Descent on Perturbed Objectives" (Watkins and Arora, arXiv:2610.02716).

## Overview

Objective perturbation makes a model private by adding a random linear term to the training loss. The standard privacy proof covers the exact minimizer, but real training stops after a finite number of gradient descent steps. This project studies that gap with two experiments on L2-regularized logistic regression (Breast Cancer dataset, rows scaled to norm at most 1).

## Experiments

1. Test accuracy against epsilon for gradient descent with 5, 20 and 100 steps, compared with the exact minimizer and a non-private model.
2. Stability of the output when one training example is replaced, using the same noise vector, compared with the theoretical bound 2 / (n * lambda).
3. Empirical privacy audit. A distinguishing test tries to tell apart models trained on two neighboring datasets (one label flipped). Clopper-Pearson confidence intervals on the true and false positive rates give a lower bound on the epsilon the finite iterate actually achieves, which is compared with the claimed epsilon.

## Results

Accuracy rises with epsilon. At small epsilon, early stopping gave higher accuracy than the exact minimizer, while at large epsilon more steps were better. The sensitivity to one changed example grew with the number of steps and leveled off below the theoretical bound. In the audit, the empirical epsilon stayed below the claimed epsilon for every setting (about 0 at epsilon 1, and between 0.7 and 0.9 at epsilon 8), so no violation was found for stopped iterates. A lower bound from one attack does not prove privacy, and the audit uses 1000 runs per world, so small differences between step counts are within noise.

## Files

- `dp_gd_objective_perturbation.ipynb`: the full notebook (numpy, scipy, scikit-learn, matplotlib).

## Note

This is a small empirical study on one dataset with a fixed regularization strength. It is not a proof of a privacy guarantee for the stopped iterate.

## References

- K. Chaudhuri, C. Monteleoni, A. Sarwate. Differentially Private Empirical Risk Minimization. JMLR, 2011.
- A. Watkins, R. Arora. Differential Privacy of Gradient Descent on Perturbed Objectives. arXiv:2610.02716.
