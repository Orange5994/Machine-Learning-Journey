# 1. Machine Learning Journey

My machine learning notebook collection: algorithms implemented from scratch and
with libraries, the maths behind them, and small practical projects, added as I learn.

## 2. Table of Contents

1. [Project Title & Description](#1-machine-learning-journey)
2. [Table of Contents](#2-table-of-contents)
3. [Project Overview](#3-project-overview)
4. [Features](#4-features)
5. [Screenshots / Demo](#5-screenshots--demo)
6. [Technology Stack](#6-technology-stack)
7. [System Architecture](#7-system-architecture)
8. [Project Structure](#8-project-structure)
9. [Installation & Setup](#9-installation--setup)
10. [Usage Guide](#10-usage-guide)
11. [API Documentation](#11-api-documentation)
12. [Database Schema](#12-database-schema)
13. [Testing](#13-testing)
14. [Security](#14-security)
15. [Contributing](#15-contributing)
16. [Contact & Acknowledgements](#16-contact--acknowledgements)

## 3. Project Overview

Understanding **why** an algorithm works matters as much as knowing how to call
it. So each topic is implemented from scratch first (NumPy, plain Python), then
compared with the library version. Every notebook has a matching `.py` export.

## 4. Features

What is in the repository today:

| Area | Topic | Files |
|---|---|---|
| Supervised | Linear regression (basic, on a student dataset) | `linear_regression.py`, notebook, `student_info.csv` |
| Supervised | Gradient descent | `gradient_descent.py`, notebook |
| Supervised | Mini-batch gradient descent | `mini_batch_gradient_descent.py`, notebook |
| Supervised | Naive Bayes (Play Tennis dataset) | notebook |
| Unsupervised | Apriori algorithm, supermarket basket analysis | `.py`, notebook, dataset |
| Unsupervised | K-Means clustering with the elbow method | notebook, PDF of methods for choosing K |

Planned next: batch and stochastic gradient descent (folders are ready),
logistic regression, decision trees, random forest, SVM, PCA, neural networks.

## 5. Screenshots / Demo

The notebooks are saved with their outputs, so GitHub shows every chart and table
directly: open any `.ipynb` file in the browser.

## 6. Technology Stack

Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn, mlxtend (Apriori),
kagglehub (dataset download), Jupyter / Google Colab.

## 7. System Architecture

Not applicable: each notebook is a standalone lesson.

## 8. Project Structure

```text
Machine-Learning-Journey/
├── Supervised_Learning/
│   ├── Linear Regression/
│   │   ├── Linear_Regression_Basic Code/      # notebook, .py, DataSet/student_info.csv
│   │   └── Gradient_Descent/                  # GD, mini-batch GD (batch and stochastic: planned)
│   └── Naive_Bayes_Classifer/                 # Play Tennis notebook
├── Unsupervised-Learning/
│   ├── Association_Rule_Mining/Apriori_Algorithm/
│   └── K-Means Clustering/                    # elbow method notebook + PDF
├── LICENSE
└── README.md
```

## 9. Installation & Setup

```bash
git clone https://github.com/Orange5994/Machine-Learning-Journey.git
cd Machine-Learning-Journey
pip install numpy pandas matplotlib seaborn scikit-learn mlxtend kagglehub jupyter
jupyter notebook
```

Or open any notebook directly in Google Colab.

## 10. Usage Guide

Open a topic's notebook and run the cells top to bottom. The `.py` files are the
same code exported from Colab and can be run with `python <file>.py`. Where a
notebook reads a dataset, check that its path points to the CSV in the same folder.

## 11. API Documentation

Not applicable.

## 12. Database Schema

Not applicable; the small datasets are CSV files next to their notebooks.

## 13. Testing

No automated tests. Results are checked by comparing the from-scratch version with
the library version in the same notebook.

## 14. Security

No secrets or personal data are stored here.

## 15. Contributing

This is my learning log, but corrections and suggestions are welcome as issues.

## 16. Contact & Acknowledgements

- Author: **Sahil Kumar** · GitHub [@Orange5994](https://github.com/Orange5994)
- *"The best way to learn machine learning is not only to use algorithms but to understand and build them."*
