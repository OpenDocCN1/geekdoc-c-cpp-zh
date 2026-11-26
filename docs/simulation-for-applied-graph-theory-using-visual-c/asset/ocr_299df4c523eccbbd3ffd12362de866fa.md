If the eigenvalues \(\lambda_i\) are in the ordered sequence \(\lambda_1 \ge \lambda_2 \ge ... \ge \lambda_n\) then \(\lambda = [\lambda_1 \lambda_2 ... \lambda_n]\) is the spectrum of matrix \(A\) with the corresponding eigenvectors \(v_1, v_2, ..., v_n\) such that

```
A = \sum_{i=1}^n \lambda_i v_i v_i^T
```

where \(v_1, v_2, ..., v_n\) are the orthogonal basis, \(|v_1| = |v_2| = ... = |v_n| = 1\).

If \(\lambda_i\) and \(\lambda_j\) are two distinct eigenvalues of a symmetric matrix \(A\), then their corresponding eigenvectors should be \(<v_i, v_j> = 0\). The largest eigenvalue is \(\lambda_{max} = max \frac{v^T A v}{v^T v}\) while the smallest eigenvalue is \(\lambda_{max} = min \frac{v^T A v}{v^T v}\). \(A\) is positive-definite if all the eigenvalues are greater than 0. In a regular graph, the degree of the nodes is an eigenvalue of its matrix adjacency graph.

The eigenvalues give rise to a special matrix called a Laplacian matrix, \(L\). This type of matrix is a square and symmetric matrix formed from the following relationship:

```
L = D - A
```

The Laplacian \(L\) has some unique properties. First, \(L\) is symmetric and a positive-definite, which suggests all eigenvalues of the matrix are real. In addition, 0 is one of the eigenvalues of the matrix while all other eigenvalues of \(L\) are positive. Another property is for every vector \(v\),

```
v^T L v = \frac{1}{2} \sum_{i,j=1}^n w_{ij} (v_i - v_j)^2
```

As well, the multiplicity of eigenvalue 0 is the trace of the matrix which gives the number of connected components of graph

```
trace(A) = \sum_{i=1}^n a_{ii} = \sum_{i=1}^n \lambda_i
```