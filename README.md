

# Imbalanced Tabular Deep Learning

## Research Overview

An empirical investigation of tabular deep learning architectures, gradient-boosted decision trees, and cost-sensitive optimization under severe class imbalance.

This research evaluates whether class-weighted training improves minority-class recognition and how modern deep learning architectures compare with traditional gradient-boosted decision trees.

**Author:** Sabur Saigani  
**Institution:** San José State University  
**Department:** Computer Science  
**Course:** CS271  
**Year:** 2026

## Research Paper and Implementation

- [Full IEEE-Style Research Paper](CS271_Final_Research_Paper_SaburSaigani.pdf)
- [Experimental Notebook](CS271_Final_Research_Experiment.ipynb)
- [Experimental Results](results/)
- [Research Figures](figures/)
- [Experiment Configuration](configuration/)

## Research Objectives

- Compare deep learning and gradient-boosted tree architectures.
- Investigate cost-sensitive learning under severe class imbalance.
- Evaluate minority-class recognition beyond overall accuracy.
- Perform systematic hyperparameter optimization.
- Document a reproducible experimental workflow.

## Dataset

The experiments use the UCI White Wine Quality dataset.

| Dataset Property | Value |
|---|---:|
| Original observations | 4,898 |
| Cleaned observations | 3,961 |
| Numerical features | 11 |
| Target classes | 3 |
| Training split | 70% |
| Validation split | 15% |
| Testing split | 15% |
| Random seed | 42 |

The target variable is grouped into Low, Medium, and High quality classes.

## Model Architectures

### Deep Learning

- Multilayer Perceptron (MLP)
- TabNet
- FT-Transformer

### Gradient-Boosted Decision Trees

- XGBoost
- LightGBM

Each architecture was evaluated under standard and class-weighted training conditions, resulting in 40 experimental configurations across 10 model-training combinations.

A majority-class classifier was included as a baseline.

## Research Methodology

1. Dataset acquisition and exploratory data analysis.
2. Data cleaning and duplicate removal.
3. Target encoding and class distribution analysis.
4. Stratified training, validation, and testing splits.
5. Training-only feature standardization for neural models.
6. Standard and cost-sensitive model training.
7. Hyperparameter optimization using validation Macro-F1.
8. Final evaluation on the held-out test dataset.
9. Performance comparison and confusion matrix analysis.

## Final Experimental Results

All metrics are reported as percentages.

| Model | Accuracy | Macro-F1 | Balanced Accuracy | Low-Class Recall |
|---|---:|---:|---:|---:|
| Majority Baseline | 74.79 | 28.53 | 33.33 | 0.00 |
| Standard MLP | 77.48 | 50.30 | 46.88 | 11.54 |
| Weighted MLP | 67.56 | 55.39 | **66.30** | **61.54** |
| Standard XGBoost | 77.48 | 53.80 | 48.91 | 19.23 |
| Weighted XGBoost | 72.61 | 58.08 | 59.90 | 34.62 |
| Standard LightGBM | **77.65** | 52.65 | 48.36 | 15.38 |
| Weighted LightGBM | 73.95 | **61.53** | 64.31 | 46.15 |
| Standard TabNet | 74.96 | 42.25 | 41.01 | 3.85 |
| Weighted TabNet | 57.82 | 47.98 | 61.91 | 57.69 |
| Standard FT-Transformer | 76.81 | 44.34 | 44.12 | 0.00 |
| Weighted FT-Transformer | 69.08 | 55.30 | 63.24 | 57.69 |

## Key Findings

- Weighted LightGBM achieved the highest Macro-F1 of 61.53%.
- Weighted MLP achieved the highest balanced accuracy of 66.30%.
- Weighted MLP achieved the highest minority-class recall of 61.54%.
- Standard LightGBM achieved the highest overall accuracy of 77.65%.
- Optimized weighted configurations improved Macro-F1, balanced accuracy, and minority-class recall across all five architectures, while reducing overall accuracy.

These findings highlight the importance of selecting appropriate evaluation metrics for imbalanced classification problems.

## Performance Visualizations

### Macro-F1 Comparison

![Macro-F1 Comparison](figures/test_macro_f1_comparison.png)

### Balanced Accuracy Comparison

![Balanced Accuracy Comparison](figures/test_balanced_accuracy_comparison.png)

### Minority-Class Recall Comparison

![Minority-Class Recall Comparison](figures/test_low_class_recall_comparison.png)

Additional visualizations and confusion matrices are available in the [figures directory](figures/).

## Technologies and Libraries

- Python
- PyTorch
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- XGBoost
- LightGBM
- PyTorch TabNet
- RTDL
- Google Colab
- Jupyter Notebook
- LaTeX / Overleaf

## Repository Structure

    Imbalanced-Tabular-Deep-Learning/
    ├── configuration/
    │   ├── best_hyperparameters.json
    │   └── experiment_configuration.json
    ├── figures/
    │   └── confusion_matrices/
    ├── results/
    ├── CS271_Final_Research_Experiment.ipynb
    ├── CS271_Final_Research_Paper_SaburSaigani.pdf
    ├── requirements.txt
    ├── .gitignore
    └── README.md

## Reproducing the Experiments

1. Clone or download this repository.
2. Open the experimental notebook in Google Colab or a compatible Jupyter environment.
3. Review the recorded software dependencies in requirements.txt.
4. Follow the notebook's setup instructions.
5. Execute the notebook cells sequentially.
6. Compare the generated metrics with the exported experimental results.

The original experiments were conducted in a CPU-based environment using a fixed random seed. Independent end-to-end reproduction has not yet been verified.

## Limitations and Future Research

- Evaluation is limited to a single tabular dataset.
- The minority class contains relatively few observations.
- Independent hyperparameter optimization limits causal conclusions about class weighting alone.
- Future work should include additional datasets, repeated experiments, broader hyperparameter searches, and alternative imbalance-handling techniques.

## Author

**Sabur Saigani**

Graduate Student in Computer Science  
San José State University

Research interests:
Artificial Intelligence, Machine Learning, Deep Learning, and Data Science.

GitHub: [Sabursaigani](https://github.com/Sabursaigani)

## Acknowledgments

This research was conducted as part of the CS271 graduate course at San José State University.
