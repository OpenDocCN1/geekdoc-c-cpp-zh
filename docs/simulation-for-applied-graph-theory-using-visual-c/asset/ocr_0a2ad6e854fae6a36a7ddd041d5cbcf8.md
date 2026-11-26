deleting some edges in G to remove cycles. There are many spanning trees in the graph. For the weighted graph in Figure 1.3, finding the *minimum spanning tree* becomes one tricky problem in graph theory. The problem is about finding the spanning tree of the given graph where the total weights are minimum.

Understanding the properties of a tree contributes to understanding an area of computer science known as data structure. This field of study is needed for relating objects in a graph by organizing them into structured and hierarchical entries. A good application of data structure is in a database management system that organizes raw data into columns (fields) and rows (records). A tree is also a model commonly used in routing, transportation, and scheduling problems. For example, broadcasting a message from a node requires finding the minimum spanning tree of the graph (network) so that the message reaches all the nodes at the quickest time possible.

# 1.2 Spectral Graph Theory

Spectral graph theory is an area of mathematics that relates the characteristic polynomial and eigenvectors and their corresponding eigenvectors of a matrix with the properties of a graph. In other words, spectral graph theory analyzes the spectrum of the matrix representing the graph. *Spectrums* are the eigenvectors of a graph ordered by the magnitude of their corresponding eigenvalues. Eigenvalues and eigenvectors provide global information about the structure of the graph. Therefore, these items play an important role in providing solutions to several problems in graph theory, among them graph coloring, graph partitioning, graph clustering, and minimum spanning tree.

A square matrix $A$ of size $n \times n$ is always associated with eigenvalues and eigenvectors. *Eigenvalues* $\lambda_i$ of the matrix for $i = 1, 2, ..., n$ are real or complex scalar values that form a system of linear equations from the following relationship:

```
A v = \lambda v (1.5)
```

In the above equation, $A$ is a matrix, $\lambda = [\lambda_i]$ is the set of eigenvalues, and $v$ is the corresponding set of eigenvectors. It can be seen that the system of linear equations produces a characteristic polynomial through the identity matrix $I$ according to the following steps:

```
A v = \lambda I v
A v - \lambda I v = 0
(A - \lambda I) v = 0

|A - \lambda I| = 0 (1.6)
```

The characteristic polynomial is obtained from Equation 1.6 to produce a set of real and complex eigenvalues $\lambda_i$ and the corresponding eigenvectors $v$.

One important feature of a simple graph is that its adjacency matrix is always symmetric. This means the matrix has real eigenvalues and a complete set of orthonormal eigenvectors. In an adjacency matrix, the set of graph eigenvalues is called the *spectrum* of the graph. If all the eigenvalues are integers, then the graph is said to be an *integral graph*.