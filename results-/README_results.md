## Results

The baseline experiments use DNA-735 training and DNA-180 test datasets, with 196,736 and 65,219 residue windows respectively, as reported by the notebooks. Only runs with consistent reported test support (60,964 non-binding and 4,255 DNA-binding residues) are compared. The test set contains just 6.52% binding residues; an all-negative classifier would attain 93.48% accuracy while detecting no binding residues. We therefore focus on positive-class F1, precision, recall and ROC-AUC rather than accuracy alone.

### 1. Sequence context and feature representation

![Window size and representation comparison](figures/01_context_and_features.png)

Both physicochemical and k-mer representations were evaluated at window sizes 11, 13, 15, 17 and 19, using the same reported training and test sizes. The four classifiers used matching hyperparameter settings across these baseline experiments. Physicochemical features yielded higher ROC-AUC than k-mer features for all four classifiers at windows 11–17. The window-19 k-mer results show the same pattern, but are marked provisional because the notebook retains test-set mean imputation and test missingness was not verified.

- **Logistic regression:** binding-class F1 improved only slightly with increasing physicochemical context (0.200 to 0.205).
- **Random forest:** physicochemical binding-class F1 remained relatively stable (0.222–0.227); k-mer binding-class F1 decreased from 0.189 at window 11 to 0.182 at window 17 (0.179 at window 19, provisional).
- **XGBoost:** physicochemical ROC-AUC increased from 0.736 to 0.746, while binding recall remained low (1.5–2.6%). ROC-AUC alone does not capture positive-class detection at the operating threshold.
- **MLP:** despite a useful ROC-AUC, the physicochemical baseline rarely identified binding residues at the reported classification threshold.

Increasing the window size did not produce a consistent practical improvement in binding-class F1.

### 2. Class imbalance: combined features at window 19

![Random undersampling and binding-class metrics](figures/02_undersampling_tradeoff.png)

Using the combined physicochemical and 1/2-mer representation, random undersampling balanced the training classes (18,611 examples per class). On the reported unchanged test split, XGBoost's binding recall increased from 0.030 to 0.641 and F1 from 0.057 to 0.219, while precision decreased from 0.440 to 0.132. Random forest recall increased from 0.392 to 0.649, but F1 decreased from 0.240 to 0.213. Thus, balancing the training data can increase sensitivity at the cost of more false positives.

The combined-feature random forest without resampling achieved a binding-class F1 of 0.240 and ROC-AUC of 0.729. Its hyperparameters differ from the physicochemical and k-mer baselines, so this result does not isolate the benefit of feature fusion.

[Full selected results (CSV)](results.csv)

### Scope and limitations

The comparisons summarize saved notebook outputs, not new independent model runs or statistical significance tests. Matching paths, saved dimensions and class supports support the comparisons, but exact row identity and data provenance cannot be independently confirmed without the source tables. The window-13 physicochemical notebook includes additional train-fitted median imputation and column alignment. The rerun of the 19-residue k-mer-only experiment uses the full reported data split, but its code retains test-set mean imputation; whether the operation altered any test values remains unverified. Its scores are therefore provisional and marked with open symbols in the first figure. The older physicochemical resampling experiments are excluded from the main comparison because of inconsistent dataset information or experimental protocols. Combined-feature MLP results are excluded because their training and test preprocessing differ.

The repository includes three representative 10-row samples from the 19-residue physicochemical, k-mer and combined feature tables. The full feature tables are omitted because of their size; the original feature-extraction implementation is not available here. The notebooks start from prepared feature tables.
