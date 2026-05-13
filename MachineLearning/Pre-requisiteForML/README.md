goals of this course
1. experts in ML (How ML work)
2. enable you to build ML model (decide problem is good ML problem)
3. enable to doing ML research

Prerquisite of ML
1. Math and CS
2. Statistics
3. Big o notations
4. computation vs memory
5. writing non-trivial program in python numpy
6. recursion curnel method
7. probability (big)
   1. random variable
   2. distribution
8.  linear algebra
    1.  multivariate calculus
    2.  gradients and hessians
    3.  eigenvalue, eigenvector
    4.  vector
    5.  Metrices
9.  
<p align="center">
  <img src="src/ml_prerequisites_roadmap.svg" width="500">
</p>


Here's a detailed breakdown of every layer in the roadmap:

## 🔢 Tier 1 — Mathematics (Foundation)

This is the most important and most skipped part. ML is applied math — you can't truly understand why algorithms work without it.

**Linear Algebra** — vectors and matrices are how data is represented. You need dot products, matrix multiplication, transpose, inverse, and eigenvalues/eigenvectors (critical for PCA). Think of every dataset as a matrix.

**Calculus —** ML models learn by minimizing error. You need derivatives (how does output change when input changes?), partial derivatives, the chain rule (backbone of backpropagation), and gradients. Multivariable calculus is essential for optimizers like gradient descent.

**Probability & Statistics —** you need probability distributions (Gaussian, Bernoulli, etc.), Bayes' theorem, expectation and variance, hypothesis testing, p-values, and confidence intervals. Statistics tells you whether your model is actually learning something meaningful or just memorizing noise.

## 💻 Tier 2 — Programming & Data Handling
**Python** is the language of ML. Master these libraries: `NumPy` (array math), `Pandas` (data manipulation), `Matplotlib`/`Seaborn` (visualization). Also learn basic Python OOP, list comprehensions, and file I/O.

**Data literacy —** real-world data is messy. Learn exploratory data analysis (EDA), handling missing values, outlier detection, encoding categorical variables, feature scaling (normalization vs standardization), and building data pipelines.

## 🤖 Tier 3 — Core Machine Learning
**Supervised Learning —** the most used paradigm. Learn linear regression, logistic regression, decision trees, random forests, SVMs, k-nearest neighbors, and gradient boosting (XGBoost, LightGBM).

**Unsupervised Learning —** K-means clustering, DBSCAN, hierarchical clustering, PCA, t-SNE, and autoencoders.
Model Evaluation — accuracy, precision, recall, F1-score, ROC-AUC, MSE, MAE, R². Learn cross-validation, train/test splits, and how to detect overfitting and underfitting.

## ⚙️ Tier 4 — Intermediate Skills
**Feature engineering —** often determines whether your model succeeds more than the algorithm itself. Learn feature selection, polynomial features, encoding schemes, and domain-specific transformations.

**Neural Networks —** understand the perceptron, forward pass, loss functions, backpropagation, activation functions (ReLU, sigmoid, softmax), batch normalization, dropout, and optimizers (Adam, SGD).

**ML Frameworks —** `Scikit-learn` for classical ML, `PyTorch` or `TensorFlow`/`Keras` for deep learning. `PyTorch` is preferred in research; `TensorFlow` is popular in production.

## 🚀 Tier 5 — Advanced
**Deep Learning specializations —** CNNs for images (convolution, pooling, ResNet), RNNs/LSTMs for sequences, and Transformers (self-attention, BERT, GPT architecture) for NLP and beyond.

**MLOps —** how to deploy, monitor, and maintain models in production. Learn Docker, model versioning (MLflow), REST APIs (FastAPI/Flask), and cloud platforms (AWS SageMaker, GCP Vertex AI).

**Research skills —** read papers on arXiv, reproduce results, contribute to open source. Sites like Papers with Code help you find implementations.

## 🏆 Tier 6 — Expert
At the expert level, you specialize: computer vision, NLP, reinforcement learning, generative AI, or ML systems design. You're reading new papers weekly, running ablation studies, and possibly publishing your own research.


**Tip:** Don't wait until you're "ready" in math before touching code. Learn math and practice concurrently — the math makes more sense when you see it in action. Click any box in the diagram above for a deep dive into that topic!