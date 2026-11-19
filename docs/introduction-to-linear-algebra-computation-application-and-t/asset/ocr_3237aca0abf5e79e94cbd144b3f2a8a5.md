+   5. Prove that a skew-symmetric matrix has 0's on its diagonal.
+   
+   6. Show that if \( a \in \mathbb{R} \) and \( A, B \) are symmetric matrices, then so is \( aA + B \).
+   
+   7. Show that if \( A \) and \( B \) are skew-symmetric matrices, then so is \( aA + bB \), for any scalars \( a, b \).
+   
+   8. Show that if \( A \) and \( B \) are skew-symmetric and \( AB = BA \), then \( AB \) is symmetric.
+   
+   9. Prove properties 0, 2, 4-6 and 8 of Theorem 1.4.
+   
+   10. Prove properties i and ii of Theorem 1.5.

# 1.5 MATRIX MULTIPLICATION

Here, we present another operation applicable in \( M_{mn} \) in which the inputs are two matrices and the output is another matrix. Although this is not an operation indicative of a vector space, it is an essential ingredient in what will follow.

**Definition 1.11** Let \( A = [a_{ij}] \in M_{mn} \) and \( B = [b_{ij}] \in M_{nr} \). Then the product \( C = [c_{ij}] = AB \in M_{mr} \) is defined as follows:
\( c_{ij} = \sum_{k=1}^n a_{ik}b_{kj} \).

Notice that to perform matrix multiplication on matrices, it is necessary that the number of columns in \( A \) be equal to the number of rows in \( B \) and the resulting matrix has the same number of rows as \( A \) and the same number of columns as \( B \). Perhaps a simpler way to remember the entries of \( C \) is that the \( ij \)th entry of \( C \) is obtained by taking the dot product of the \( i \)th row of \( A \) with the \( j \)th column of \( B \). Conversely, one can define dot product in terms of matrix multiplication. Indeed, if \( v, w \in \mathbb{R}^n \), then \( v \cdot w = v^T w \), where \( v \) and \( w \) are viewed as \( n \times 1 \) column matrices. This is sometimes a useful representation of dot product when demonstrating certain proofs.

# Example 1.10

```
\(\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix} \begin{bmatrix} 1 & -1 & 1 \\ -1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} = \begin{bmatrix} (1)(1) + (2)(-1) + (3)(0) & (1)(-1) + (2)(0) + (3)(1) & (1)(1) + (2)(1) + (3)(1) \\ (4)(1) + (5)(-1) + (6)(0) & (4)(-1) + (5)(0) + (6)(1) & (4)(1) + (5)(1) + (6)(1) \end{bmatrix} = \begin{bmatrix} -1 & 2 & 6 \\ -1 & 2 & 15 \end{bmatrix} \).
```