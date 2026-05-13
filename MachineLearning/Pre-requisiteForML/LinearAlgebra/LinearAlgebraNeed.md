## 1. Scalars, Vectors & Matrices
Everything in ML is data, and data lives in these three structures. A scalar is a single number (like a temperature reading). A vector is an ordered list of numbers — one data sample with multiple features is a vector. A matrix is a 2D grid of numbers — your entire dataset is a matrix where rows are samples and columns are features.

## 2. Vector Operations — the core of how ML computes
**Dot product** is the single most important operation. It measures how much two vectors point in the same direction and is used in every linear model, attention mechanism, and similarity search.

`a · b = a₁b₁ + a₂b₂ + ... + aₙbₙ`

A neuron in a neural network literally computes a dot product: your input features × learned weights, then adds a bias.

**Vector norms** measure the "length" of a vector. The L2 norm (Euclidean length) is `‖v‖ = √(v₁² + v₂² + ...)`. Used in regularization (L1/L2 penalties in Ridge and Lasso regression) and distance metrics like K-Nearest Neighbors.

**Cosine similarity** = dot product ÷ (norm of A × norm of B). Tells you the angle between two vectors — hugely important in NLP for comparing word embeddings and document similarity.

## 3. Matrix Operations — how data transforms flow
**Matrix multiplication** is how data flows through a neural network. When your input vector passes through a layer, it's being multiplied by a weight matrix. Every forward pass is a chain of matrix multiplications.

The rule: `(m×n) × (n×p) = (m×p)` — inner dimensions must match.

**Transpose flips** rows and columns (`Aᵀ`). Used constantly in computing dot products and in the backpropagation algorithm.
**Inverse** (`A⁻¹`): `A × A⁻¹ = I`. Solving linear systems with it is the basis of the normal equation for linear regression. Not all matrices have an inverse (singular matrices), which connects to dimensionality problems.


