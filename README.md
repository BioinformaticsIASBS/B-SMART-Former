# B-SMART-Former
Official implementation of the paper:

**B-SMART-Former: An Explainable Transformer-Based Deep Learning Model for Predicting Drug–Drug Interactions Between Biotech and Small-Molecule Drugs**

## Overview

B-SMART-Former is a deep learning framework for predicting interaction types between biotech and small-molecule drugs.

The model combines:

- ChemBERTa embeddings for small-molecule drugs
- Morgan fingerprints
- ProtBERT embeddings for biotech drugs
- Transformer encoder
- Residual CNN blocks
- Multi-layer perceptron classifier

Unlike previous methods, B-SMART-Former does not rely on similarity-based features, allowing prediction directly from intrinsic molecular representations.

---

## Architecture

The proposed framework consists of the following stages:

1. Feature extraction
    - ChemBERTa
    - Morgan fingerprints
    - ProtBERT

2. Feature concatenation

3. Dense projection layers

4. Transformer encoder

5. Residual CNN module

6. MLP classifier

---

## Repository Structure

├── data/
├── code
└── README.md
```
