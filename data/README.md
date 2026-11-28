# Dataset

## Original Dataset

This study uses the DNA-binding protein benchmark data provided through the GLMSite repository.

- Training dataset: DNA-735-Train.fasta
- Testing dataset: DNA-180-Test.fasta
- Task: Binary classification of DNA-binding and non-binding protein residues.

Dataset source: https://github.com/biomed-AI/nucleic-acid-binding

Reference: Song et al. (2023), Briefings in Bioinformatics.
https://doi.org/10.1093/bib/bbad360

## Feature Extraction

Protein sequences were processed using sliding windows of sizes
11, 13, 15, 17, and 19.

Three feature configurations were investigated:

- Physicochemical descriptors
- 1-mer and 2-mer sequence composition features
- Combined physicochemical and k-mer features

## Processed Data

The complete precomputed feature datasets are not included
in this repository due to their large file sizes.

Three representative samples from the window-size-19 datasets
(physicochemical, k-mer, and combined features), each containing
10 rows, are provided in the `samples/` directory to illustrate
the dataset structure and feature representations.

These samples are intended for inspection only, not for
reproducing the reported training results.

The original benchmark dataset is publicly available, but
the feature extraction scripts are not included in this repository.

## Data Usage

The original training and testing splits were retained.
Resampling was investigated to address class imbalance.

The original dataset is credited to its respective authors.
