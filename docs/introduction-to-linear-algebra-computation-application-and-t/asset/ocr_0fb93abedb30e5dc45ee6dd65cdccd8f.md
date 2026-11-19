We have also just seen above that the elementary matrix corresponding to this elementary row operation is \( E = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix} \).

To illustrate Theorem 2.8 again, notice that the product

\( EA = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix} \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} = \begin{bmatrix} 1 & 2 & 3 \\ 7 & 8 & 9 \\ 4 & 5 & 6 \end{bmatrix} = B \)

yields the same result as applying the elementary row operation to A.

**Definition 2.10** A matrix B is said to be **equivalent** to another matrix A if B can be obtained by applying a finite number of elementary row operations to A.

We can represent this equivalence by

\( A \xrightarrow{op_1} A_1 \xrightarrow{op_2} A_2 \xrightarrow{op_3} \dots \xrightarrow{op_k} B \)

**Example 2.21** a. \( B = \begin{bmatrix} 3 & 4 \\ -5 & -6 \end{bmatrix} \) is equivalent to \( A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \) since

\( A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \xrightarrow{-2R_2 + R_1} \begin{bmatrix} -5 & -6 \\ 3 & 4 \end{bmatrix} \xrightarrow{R_1 \leftrightarrow R_2} \begin{bmatrix} 3 & 4 \\ -5 & -6 \end{bmatrix} = B \).

b. \( B = \begin{bmatrix} 3 & 6 & 9 \\ 18 & 21 & 24 \\ 7 & 8 & 9 \end{bmatrix} \) is equivalent to \( A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} \) since

\( A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} \xrightarrow{3R_1} \begin{bmatrix} 3 & 6 & 9 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} \xrightarrow{2R_3 + R_2} \begin{bmatrix} 3 & 6 & 9 \\ 18 & 21 & 24 \\ 7 & 8 & 9 \end{bmatrix} = B \).

We combine all that we have covered so far in this section in the following fact:

**Theorem 2.9** If B is equivalent to A, then there exist elementary matrices \( E_1, E_2, \dots E_n \) such that \( B = E_n \cdots E_2 E_1 A \).

**Proof 2.7** This result follows from Theorem 2.8 and a simple induction proof and is left as an exercise. \(\square\)