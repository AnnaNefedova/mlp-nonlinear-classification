# Multilayer Perceptrons — Nonlinear Classification & Parameter Sensitivity

**Anna Nefedova** · HSE University · Research coursework, 2026

An experimental investigation of how activation functions, target encodings, and perturbations to learned parameters affect multilayer perceptrons on a nonlinear classification problem.

**[Visual report — all charts](RESULTS.md)** · [Research notebook](research.ipynb) · [Experiment data](results/)

## Research questions

How do activation functions and target encoding affect the learned nonlinear decision boundaries? How sensitive are the trained models to changes in selected weights and biases? The study compares four MLP configurations and examines both predictive quality and the shapes of their learned boundaries.

## Selected visual results

![Decision boundaries across four original MLP configurations](figures/decision-boundaries.png)

The two ordinal-target models learn concentric boundaries much more successfully in the original configurations. Differences in learning-rate settings limit direct causal interpretation; a matched-rate sensitivity experiment is also included.

![Accuracy as individual weights or biases are perturbed](figures/parameter-sensitivity.png)

Perturbing a selected output bias can dramatically change accuracy. This illustrates sensitivity to model parameters without claiming that the entire network is robust or fragile. [Full visual report](RESULTS.md).

## Research design

- Generated **750 synthetic 2D observations** from three non-overlapping concentric classes.
- Used a stratified 70/30 train/test split and a single hidden layer with 16 neurons.
- Compared tanh and ReLU, scalar ordinal labels and three-output one-hot targets.
- Visualized decision boundaries and training-loss curves.
- Perturbed individual output biases and input-to-hidden weights without retraining, and evaluated test accuracy and predicted-class coverage.

The experiment uses `MLPRegressor` with squared-error training, converting outputs to classes by rounding/clipping or argmax. It does not use softmax classification or calibrated probabilities.

## Original coursework results

| Activation | Encoding | Train accuracy | Test accuracy | Test macro F1 |
| --- | --- | ---: | ---: | ---: |
| tanh | Scalar ordinal | 99.43% | **98.67%** | 98.67% |
| ReLU | Scalar ordinal | 98.86% | 98.22% | 98.22% |
| tanh | One-hot | 76.00% | 77.33% | 73.22% |
| ReLU | One-hot | 76.19% | 75.56% | 70.38% |

All original accuracy values were reproduced by running the reorganized notebook. The tanh one-hot model uses a learning rate of 0.009, while the other models use 0.001.

### Parameter sensitivity

Shifting the selected output bias by +2 reduced test accuracy to 33.33% for all four original models. For the selected input-to-hidden weight, even large perturbations of ±100 did not eliminate any class from predictions in the original experiment. These results concern only the chosen parameter coordinates and fixed models.

### Additional method check

A matched-learning-rate experiment (0.001 for all configurations, three initialization seeds on the same split) is included. Mean test accuracy was 98.81%, 98.22%, 41.48% and 80.15%, respectively, in the table's model order. This emphasizes the dependence on optimization settings and initialization rather than establishing universal superiority of one encoding or activation.

## Repository structure

- [RESULTS.md](RESULTS.md) — full visual report and interpretation.
- [figures/](figures/) — standalone PNG figures.

- [research.ipynb](research.ipynb) — complete runnable notebook with data generation, metrics, plots, experiments and interpretation.
- [results/](results/) — baseline comparison, bias and weight sensitivity sweeps, matched-rate seed results and summary.
- [requirements.txt](requirements.txt) — tested environment.

## View the project

Start with the images in this README or open the [visual report](RESULTS.md) to browse all figures. The notebook is the reproducible code-and-analysis artifact; GitHub normally renders it as a notebook. If the notebook opens as raw JSON or its preview fails, use the standalone visual report or open the notebook in Jupyter.

## Run locally

```bash
pip install -r requirements.txt
jupyter lab
```

Open `research.ipynb` from the repository root and run all cells. No external dataset is needed; the synthetic observations are generated using a fixed random seed.

## Limitations

A single geometric dataset and split are used; scalar labels follow the radial ordering of classes. The original learning rates differ, and the added matched-rate check uses only three initialization seeds. The perturbations target a small number of individual parameters, so the study does not quantify global robustness. Test-set perturbation results are exploratory, not independent evidence for tuned models.

**Tools:** Python, NumPy, pandas, Matplotlib, scikit-learn.

The original coursework experiments and research questions are the author's. English documentation, code reorganization, reproducibility checks, additional metrics and the matched-rate experiment were prepared with AI assistance.
