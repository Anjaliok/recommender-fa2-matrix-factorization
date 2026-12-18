# Matrix Factorization with Biases on MovieLens 100K

FA2 research paper study, implementation and report.
Course: Recommender System (MIT31PE03B), M.Tech. AI and Data Science, PCCOE Pune.
Author: Anjali Dinesh Raut (PRN 126M1K008)

## Paper
Y. Koren, R. Bell and C. Volinsky, "Matrix factorization techniques for
recommender systems", IEEE Computer, 42(8), 30-37, 2009.

## What this project does
- Implements biased matrix factorization trained with stochastic gradient
  descent and L2 regularization, written in NumPy.
- Compares it with four other methods: global mean, item mean, bias-only
  model and item-based collaborative filtering (adjusted cosine).
- Evaluates on MovieLens 100K with RMSE, MAE and NDCG@10.

## Setup
- Dataset: MovieLens 100K (downloaded automatically by the notebook)
- Splits: 70% train, 10% validation, 20% test; seeds 42 to 46
- Final model: k = 100 factors, lambda = 0.1, learning rate 0.01,
  early stopping on validation RMSE

## Results (mean over 5 splits)
| Model | RMSE | MAE | NDCG@10 |
|---|---|---|---|
| Global mean | 1.1277 | 0.9466 | 0.8443 |
| Item mean | 1.0286 | 0.8205 | 0.9122 |
| Bias only | 0.9441 | 0.7469 | 0.9127 |
| Item-based CF | 0.9295 | 0.7292 | 0.9193 |
| MF with biases | 0.9181 | 0.7260 | 0.9222 |

## How to run
1. Open `FA2_MF_complete.ipynb` in Google Colab.
2. Click Runtime, then Run all. It takes about 40 minutes or more.

## Libraries
Python, NumPy, pandas, Matplotlib. No recommender library was used.
