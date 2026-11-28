# DNA-Binding Site Prediction in Proteins

**A comparative study of sequence representations, local context and class imbalance**

Undergraduate course project | CSE443: Bioinformatics | BRAC University

**Authors:** Samarpita Paul Deeptisree and Faiza Tabassum Raita

## Overview

This project explores how to predict DNA-binding residues from protein amino acid sequences. We compare feature representations, sliding-window sizes, machine learning models and training-set balancing to understand what improves binding-residue detection.

## Dataset

We use the DNA-binding subset of the [GLMSite benchmark](https://github.com/biomed-AI/nucleic-acid-binding), with its predefined DNA-735 training and DNA-180 test splits.

| Split | Residue windows |
|---|---:|
| DNA-735 (training) | 196,736 |
| DNA-180 (testing) | 65,219 |

Each residue is labeled as binding (1) or non-binding (0). Only 6.52% of the test residues are binding; predicting every residue as non-binding would already yield 93.48% accuracy.

Three 10-row samples of the window-19 physicochemical, k-mer and combined feature tables are provided in `data/samples/`. The full feature tables are omitted due to their size.

## Experimental design

| Component | Configurations |
|---|---|
| Local context | Residue-centered windows of 11, 13, 15, 17 and 19 amino acids |
| Features | Physicochemical descriptors; 1-mer and 2-mer frequencies; combined representation |
| Models | Logistic Regression, MLP, Random Forest and XGBoost |
| Class imbalance | Baseline experiments and training-only random undersampling of combined features at window 19 |
| Evaluation | Binding-class precision, recall and F1, macro-F1, ROC-AUC and accuracy |

The k-mer representation contains 20 single-amino-acid and 400 adjacent amino-acid-pair features. Logistic Regression and MLP use training-fitted feature scaling. Baseline Logistic Regression and Random Forest also use balanced class weights.

## Results

The following figures summarize the saved outputs of the updated experiments. F1 here refers to the DNA-binding class unless specified otherwise.

### 1. Effect of window size and feature representation

![Binding-class F1 and ROC-AUC across window sizes and feature types](results-/figures/01_context_and_features.png)

- Physicochemical features achieved higher ROC-AUC than k-mer features for all four classifiers at windows 11–17. This does not mean that they performed better on every metric.
- Random Forest achieved relatively stable binding-class F1 with physicochemical features (0.222–0.227). Increasing the window size did not produce a consistent improvement.
- XGBoost achieved ROC-AUC of 0.746 with physicochemical features at window 19, but detected only 2.6% of binding residues at the reported classification threshold.

The open symbols at window 19 indicate provisional k-mer results because test-set mean imputation remains in the notebook and its effect is unverified.

### 2. Effect of class imbalance handling

![Binding-class precision, recall and F1 before and after random undersampling](results-/figures/02_undersampling_tradeoff.png)

With combined features at window 19, random undersampling increased XGBoost's binding-class recall from 0.030 to 0.641 and F1 from 0.057 to 0.219, while precision fell from 0.440 to 0.132. For Random Forest, recall increased from 0.392 to 0.649, but F1 decreased from 0.240 to 0.213.

Balancing the training data can improve detection of binding residues, but more detections may come at the cost of false positives. The combined-feature models use different hyperparameters from the single-representation baselines, so the effect of feature fusion cannot be isolated.

[View the selected experimental results (CSV)](results-/results.csv)

## Running the experiments

1. Install dependencies using `pip install -r notebooks/requirements.txt`.
2. Open a notebook from `notebooks/` in Google Colab or Jupyter.
3. Provide the complete matching training and testing feature files and update the paths if needed.
4. Run the notebook cells sequentially.

The sample files illustrate feature structure only; they cannot reproduce the reported training results.

## Limitations

- The experiments rely on a single benchmark's predefined dataset splits.
- The original feature-extraction implementation is not included.
- The dataset exhibits substantial class imbalance, limiting reliable identification of DNA-binding residues.
- Sequence-based engineered features do not explicitly model three-dimensional protein structure.

## Reference

[GLMSite benchmark paper](https://doi.org/10.1093/bib/bbad360) (2023), *Briefings in Bioinformatics*.

## Collaboration

This project was conducted collaboratively by two team members, with shared contributions to problem formulation, literature review, methodology, implementation, experimental analysis, and report preparation.
