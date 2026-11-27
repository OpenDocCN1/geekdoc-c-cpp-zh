+   3.79 Suppose that $A$ is invertible. Prove that $A^{-1}$ is invertible and $(A^{-1})^{-1} = A$.

+   3.80 Let $A$ and $B$ be invertible $n \times n$ matrices. Prove that $AB$ is invertible and $(AB)^{-1} = B^{-1}A^{-1}$. For your proof, recall that $(AB)^{-1}$ is the matrix that expresses $X$ in terms of $Y$ in the equation $ABX = Y$. If you know $A^{-1}$, what would be your first step in solving this equation?

+   3.81 Using properties of inverses and matrix multiplication, prove that if $A$ and $B$ are invertible $n \times n$ matrices, then $(B^{-1}A^{-1})(AB) = I$. How does this prove that $(AB)^{-1} = B^{-1}A^{-1}$?

+   3.82 Using properties of inverses and matrix multiplication, prove that if $A$ and $B$ are invertible $n \times n$ matrices, then $(AB)(B^{-1}A^{-1}) = I$. How does this prove that $(AB)^{-1} = B^{-1}A^{-1}$?

+   3.83 Prove that if $A$ is invertible, then so are $A^2$, $A^3$, and $A^4$. What are the inverses of these matrices? (Assume that you know $A^{-1}$.)

+   3.84 Prove that, for an invertible matrix $A$, $(A^{-1})^T = (A^T)^{-1}$. [Hint: Simplify $(A^{-1})^T A^T$.]

+   3.85 Suppose that $A$ and $B$ are invertible $n \times n$ matrices. Prove that $(AB)^2 = A^2 B^2$ if and only if $AB = BA$.

+   3.86 Let $Q$ and $D$ be $n \times n$ matrices with $Q$ invertible.
+   (a) Prove that $(Q^{-1}DQ)^2 = Q^{-1}D^2Q$. Warning: Matrix multiplication is not necessarily commutative! It is not always true that $Q^{-1}DQ = D$. It is also not in general true that for matrices $(AB)^2 = A^2 B^2$. (See Exercise 3.85.)
+   (b) What is the corresponding formula for $(Q^{-1}DQ)^3$? $(Q^{-1}DQ)^n$? Prove your answer.

+   3.87 Compute a formula for $A^n$, where 
+   $$A = \begin{bmatrix} 3 & 1 \ 1 & 3 \end{bmatrix}$$ 
+   Suggestion: Show that $A = QDQ^{-1}$ where 
+   $$Q = \begin{bmatrix} 1 & 1 \ -1 & 1 \end{bmatrix}, \quad D = \begin{bmatrix} 2 & 0 \ 0 & 4 \end{bmatrix}$$ 
+   Then use the result from Exercise 3.86.