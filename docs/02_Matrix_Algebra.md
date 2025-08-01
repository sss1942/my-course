# Lesson 2: Matrix Algebra for Multivariate Statistics (Revised)

## 1. Introduction

Matrix algebra is the language of multivariate statistics. It provides a compact and powerful way to handle large, multidimensional datasets. Understanding these concepts is not just theoretical; it's a prerequisite for understanding how techniques like PCA and Factor Analysis actually work.

## 2. Vectors

A **vector** is an ordered collection of numbers, which can be thought of as a point in a multi-dimensional space. In multivariate statistics, a single observation (e.g., one person's data) is typically represented as a vector.

*   **Row Vector:** $v = [v₁, v₂, ..., vₚ]$
*   **Column Vector:**
    $$
    v =
    \begin{bmatrix}
    v₁ \\
    v₂ \\
    \vdots \\
    vₚ
    \end{bmatrix}
    $$

### Python Example: Creating Vectors

We use the `numpy` library, the cornerstone of numerical computation in Python.

```python
import numpy as np

# Create a row vector
row_vector = np.array([1, 2, 3, 4])
print(f"Row Vector: {row_vector}")
print(f"Shape: {row_vector.shape}")

# Create a column vector
col_vector = np.array([[1], [2], [3], [4]])
print(f"\nColumn Vector:\n{col_vector}")
print(f"Shape: {col_vector.shape}")
```

### Vector Operations

*   **Addition/Subtraction:** Performed element-wise. Vectors must have the same dimension.
    $c = a + b \implies cᵢ = aᵢ + bᵢ$
*   **Scalar Multiplication:** Multiplying a vector by a single number (a scalar). Each element is multiplied by the scalar.
    $c = k \cdot a \implies cᵢ = k \cdot aᵢ$
*   **Dot Product (Inner Product):** The sum of the products of corresponding elements. The result is a scalar.
    $c = a \cdot b \implies c = \sum(aᵢ \cdot bᵢ)$

```python
# Vector Operations in Python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
k = 2

# Addition
print(f"a + b = {a + b}")

# Scalar Multiplication
print(f"k * a = {k * a}")

# Dot Product
dot_product = np.dot(a, b)
# Or using the @ operator (for Python 3.5+)
# dot_product = a @ b
print(f"a · b = {dot_product}")
```

## 3. Matrices

A **matrix** is a rectangular array of numbers arranged in rows and columns. In a data context, the entire dataset is a matrix, where rows are observations and columns are variables.

### Matrix Operations

*   **Transpose:** Swaps the rows and columns. The transpose of matrix `A` is denoted $A^T$.
*   **Multiplication:** For two matrices $A$ (size $m \times n$) and $B$ (size $n \times p$), the product $C = AB$ is a matrix of size $m \times p$. The element $C_{ij}$ is the dot product of the i-th row of $A$ and the j-th column of $B$.
    **Crucial Rule:** The number of columns in the first matrix must equal the number of rows in the second matrix.

```python
# Matrix Operations in Python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

# Transpose
print(f"Matrix A:\n{A}")
print(f"Transpose of A:\n{A.T}")

# Matrix Multiplication
C = np.dot(A, B)
# Or using the @ operator
# C = A @ B
print(f"\nMatrix Multiplication (A @ B):\n{C}")
```

### Matrix Inverse

The **inverse** of a square matrix $A$, denoted $A^{-1}$, is the matrix that, when multiplied by $A$, results in the **Identity Matrix** $I$ (a matrix with 1s on the diagonal and 0s elsewhere).

$$A A^{-1} = A^{-1} A = I$$

An inverse only exists for **square matrices** that are **non-singular** (i.e., their determinant is non-zero). The inverse is fundamental for solving systems of linear equations and is used in regression analysis.

```python
# Matrix Inverse in Python
A = np.array([[4, 7], [2, 6]])

# Check if the determinant is non-zero
if np.linalg.det(A) != 0:
    A_inv = np.linalg.inv(A)
    print(f"Inverse of A:\n{A_inv}")

    # Verification: A @ A_inv should be the identity matrix
    identity = A @ A_inv
    print(f"\nVerification (A @ A_inv):\n{np.round(identity)}") # Use round to handle floating point inaccuracies
else:
    print("Matrix A is singular and has no inverse.")
```

## 4. Eigenvalues and Eigenvectors

This is one of the most important concepts in multivariate analysis.

*   **Conceptual Idea:** For a given matrix (transformation) $A$, an **eigenvector** is a special vector that does not change its direction when the transformation $A$ is applied to it. It only gets scaled. The **eigenvalue** is the scalar factor by which the eigenvector is scaled.

### Mathematical Derivation

The defining equation is:
$$Av = \lambda v$$

Where:
*   $A$ is a square matrix.
*   $v$ is the eigenvector (a non-zero vector).
*   $\lambda$ is the eigenvalue (a scalar).

To find the eigenvalues and eigenvectors, we rearrange the equation:
$$Av - \lambda v = 0$$
$$Av - \lambda Iv = 0$$
$$(A - \lambda I)v = 0$$

For this equation to have a non-zero solution for $v$, the matrix $(A - \lambda I)$ must be singular, which means its determinant must be zero.
$$det(A - \lambda I) = 0$$

This is called the **characteristic equation**. Solving this equation for $\lambda$ gives us the eigenvalues. Once we have the eigenvalues, we can plug them back into the equation $(A - \lambda I)v = 0$ to solve for the corresponding eigenvectors $v$.

### Python Example

In practice, we never do this by hand. We use numerical libraries. Eigenvalues are crucial for PCA, as they represent the amount of variance explained by each principal component (which is an eigenvector).

```python
# Eigenvalues and Eigenvectors in Python
# Let's use a covariance matrix as a real-world example
C = np.array([[2.9, 2.1],
              [2.1, 2.9]])

eigenvalues, eigenvectors = np.linalg.eig(C)

print(f"Eigenvalues (λ): {eigenvalues}")
print(f"\nEigenvectors (v):\n{eigenvectors}")

# Note: Eigenvectors are the columns of the output matrix.
v1 = eigenvectors[:, 0]
v2 = eigenvectors[:, 1]
lambda1 = eigenvalues[0]

# Verification: Check if Av = λv for the first eigenvector
Av1 = C @ v1
lambda1_v1 = lambda1 * v1

print(f"\nVerification for first eigenvector:")
print(f"Av = {Av1}")
print(f"λv = {lambda1_v1}")
print(f"Are they close? {np.allclose(Av1, lambda1_v1)}")
```
This concludes the core matrix algebra concepts. We will see these operations, especially eigenvalues and eigenvectors, appear again and again in subsequent lessons.
