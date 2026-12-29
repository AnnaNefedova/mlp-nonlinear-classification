# MLP research — visual results

[← Project overview](README.md)

Visual report of the nonlinear classification experiment. The figures are exported from the executed research notebook and reflect its saved experiments.

## 1. Nonlinear classification problem

![Synthetic concentric three-class dataset](figures/synthetic-dataset.png)

Three non-overlapping radial classes (750 points) make simple linear separation inadequate.

## 2. Decision boundaries by model configuration

![Four decision boundary plots for tanh and ReLU with ordinal and one-hot targets](figures/decision-boundaries.png)

The scalar ordinal tanh model reached 98.67% test accuracy. The original configurations did not all have matching learning rates, so this comparison does not isolate activation and encoding effects.

## 3. Learning curves

![Learning curves for ordinal and one-hot targets](figures/training-loss-curves.png)

The optimization traces show how the training loss evolves; absolute loss magnitudes across different target encodings should not be interpreted as directly comparable classification accuracy.

## 4. Sensitivity to parameter perturbations

![Test accuracy as selected bias or weight changes](figures/parameter-sensitivity.png)

![Visual change in boundaries after selected parameter perturbations](figures/perturbed-decision-boundaries.png)

The test accuracy can change sharply when a selected output bias is shifted. The selected input-to-hidden weight behaves differently. These are one-coordinate perturbations of fixed models, not evidence of global robustness.

## Interpretation and reproducibility

See [research.ipynb](research.ipynb) for the training workflow, additional matched-learning-rate experiment and boundaries. Raw results are provided in [results/](results/).
