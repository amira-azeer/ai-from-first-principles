# Machine Learning Algorithms from Scratch

A collection of foundational machine learning algorithms implemented from scratch using pure Python and NumPy. 
This repository focuses on translating mathematical formulations (linear algebra, multivariable calculus, and probability theory) directly into clean, vectorized code—without relying on high-level ML libraries like `scikit-learn` for model training.
---

## 🎯 Motivation
Built to bridge the gap between theoretical machine learning mathematics and practical software engineering.
---

## 📂 Repository Structure

```text
├── linear_regression/
│   ├── linear_regression.py      # OLS closed-form (Normal Equation) implementation
├── logistic_regression/
│   ├── logistic_regression.py    # Binary classification via Gradient Descent & Binary Cross-Entropy
└── README.md
```
---

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Core Math & Vectorization:** NumPy
* **Visualization & Experimentation:** Matplotlib, Google Colab / Jupyter Notebooks

---

## 🗺️ Roadmap (Upcoming Additions)
* [ ] Gradient Descent solver & L1/L2 Regularization (Ridge & Lasso) for Linear Regression
* [ ] Transformers / LLMs from scratch
* [ ] Decision Trees & Random Forests (Information Gain / Gini Impurity)
* [ ] Principle Component Analysis (PCA) via Singular value Decomposition (SVD) / Eigen Decomposition
* [ ] Adam Optimizer
---

## 📊 Validation & Benchmarks
Each implementation is tested on synthetic datasets and benchmarked against `scikit-learn` to verify parameter convergence, numerical stability, and predictive accuracy.
