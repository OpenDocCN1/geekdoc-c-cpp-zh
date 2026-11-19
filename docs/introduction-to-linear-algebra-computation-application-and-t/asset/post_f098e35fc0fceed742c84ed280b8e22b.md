
\(\overrightarrow{AB} = [b_1 - a_1, b_2 - a_2, ..., b_n - a_n]\)

- 2. Use vectors to prove the following statement: The diagonals of a rhombus are perpendicular.

- 3. Use vectors to prove the following for any triangle \(ABC\): If \(D\) is the midpoint of \(AB\) and \(E\) is the midpoint of \(BC\), then \(\overrightarrow{DE}\) is parallel to \(\overrightarrow{AC}\).

- 4. Use vectors to prove that the altitude of an isosceles triangle bisects the base (hint: use components).

- 5. Use vectors to prove the following (refer to the diagram): If \(\Delta ABC\) is a right triangle, then \(d = \frac{a^2}{c}\).

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_28_0.png)

- 6. Referring to the diagram below, show by induction that the vector \(v = v_1 + v_2 + ... + v_k\).

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_28_1.png)

- 7. Verify that the standard basis vectors \(e_i (i = 1, 2, ..., n)\) for \(\mathbb{R}^n\) are unit vectors.

- 8. Referring to the diagram below depicting an arbitrary closed polygonal set of vectors, show that \( v_1 + v_2 + \cdots + v_k = 0 \) (use the previous exercise).

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_29_0.png)

## 1.4 SECOND VECTOR SPACE: MATRICES

Here now is our second example of what later will be called a vector space. First we define a matrix.

### Definition 1.8
An \( m \times n \) **matrix** is a rectangular array of scalars consisting of \( m \) rows and \( n \) columns. We say the **dimensions** of the matrix are “m-by-n or \( m \times n \).”

### Example 1.8
\(\begin{bmatrix} -1 & \pi & 6 \\ \sqrt{3} & -1.2 & 3/4 \end{bmatrix}\) is an example of a \( 2 \times 3 \) matrix.

There are several useful ways of representing a matrix. The most descriptive (and most cumbersome) is the following:

| \(a_{11}\) | \(a_{12}\) | \(\cdots\) | \(a_{1n}\) |
| :--- | :--- | :--- | :--- |
| \(a_{21}\) | \(a_{22}\) | \(\cdots\) | \(a_{2n}\) |
| \(\vdots\) | \(\vdots\) | \(\ddots\) | \(\vdots\) |
| \(a_{m1}\) | \(a_{m2}\) | \(\cdots\) | \(a_{mn}\) |

Each scalar \(a_{ij}\) is called the \(ij\)th **entry** of the matrix where \(1 \le i \le m\) and \(1 \le j \le n\). A simpler notation for a matrix is \([a_{ij}]\). We often represent a matrix simply by \(A\). Another useful way to represent a matrix is by its rows or by its columns:

\[ A = \begin{bmatrix} r_1 \\ r_2 \\ \vdots \\ r_m \end{bmatrix}, \text{ where } r_i = [a_{i1} \ a_{i2} \ \cdots \ a_{im}] \quad (i = 1, 2, \dots, m), \text{ or} \]

$A = [c_1 c_2 \cdots c_n]$, where $c_j = \begin{bmatrix} a_{1j} \\ a_{2j} \\ \vdots \\ a_{mj} \end{bmatrix} \quad (j=1, 2, \dots, n).$

We are now ready to define our second vector space.

### Definition 1.9
Consider $m \times n$ matrices for fixed positive integers $m$ and $n$. Then

- Matrices are the elements of the set

$M_{mn} = \{[a_{ij}] : a_{ij} \in \mathbb{R}\}.$

- Matrix Addition is defined entry-wise as follows:

$[a_{ij}] + [b_{ij}] = [a_{ij} + b_{ij}].$

- Scalar Multiplication is defined entry-wise as follows: If $c$ is a scalar, then

$c[a_{ij}] = [ca_{ij}].$

### Example 1.9
If $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}$ and $B = \begin{bmatrix} -1 & 3 & 2 \\ 2 & -5 & 1 \end{bmatrix}$, then $-A + 3B$ equals

\((-1) \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix} + (3) \begin{bmatrix} -1 & 3 & 2 \\ 2 & -5 & 1 \end{bmatrix}\)
\(= \begin{bmatrix} -1 & -2 & -3 \\ -4 & -5 & -6 \end{bmatrix} + \begin{bmatrix} -3 & 9 & 6 \\ 6 & -15 & 3 \end{bmatrix} = \begin{bmatrix} -4 & 7 & 3 \\ 2 & -20 & -3 \end{bmatrix} .\)

### Definition 1.10
Two matrices $[a_{ij}], [b_{ij}] \in M_{mn}$ are equal if they have the same dimensions and $a_{ij} = b_{ij}$ for all $i$ and $j$.

The following theorem proves that $M_{mn}$ is (what we will later call) a vector space:

### Theorem 1.4
For $M_{mn}$ as defined above the following properties hold:

- 0. For all $A, B \in M_{mn}$ and scalar $a$, we have $A+B, aA \in M_{mn}$.
- 1. For all $A, B \in M_{mn}$, $A+B = B+A$.
- 2. For all $A, B, C \in M_{mn}$, $(A+B)+C = A+(B+C)$.
- 3. There exists $0_{mn} \in M_{mn}$, such that for all $A \in M_{mn}$, $A+0_{mn} = A$.
- 4. For each $A \in M_{mn}$ there is a $B \in M_{mn}$ such that $A+B = 0_{mn}$.
- 5. For all $A, B \in M_{mn}$ and scalar $a$, $a(A + B) = aA + aB$.
- 6. For all $A \in M_{mn}$ and scalars $a, b$, $(a + b)A = aA + bA$.
- 7. For all $A \in M_{mn}$ and scalars $a, b$, $(ab)A = a(bA)$.
- 8. For all $A \in M_{mn}$, $1A = A$.

### Proof 1.5
We prove a few items to give the reader insight into the proper approach. The rest are left as exercises. First, set $A = [a_{ij}]$ and $B = [b_{ij}]$. To prove 1, notice that

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_31_0.png)

To prove 3, take $0_{mn}$ to be the $m \times n$ matrix filled with 0's. To prove 7, notice that

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_31_1.png)

We remark that $\mathbb{R}^n$ is just a particular example of $M_{mn}$. Namely, $\mathbb{R}^n = M_{1n}$ or $M_{n1}$. This is illustrated below:

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_31_2.png)

### 1.4.1 Special Matrix Families

We now introduce some terminology and designate names to some special matrices.

### Definitions and Examples:

- 1. The $m \times n$ zero matrix, written $0_{mn}$, is a matrix filled with 0's. For example, the $2 \times 3$ zero matrix is

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_31_3.png)

- 2. The principal diagonal of a matrix is comprised of the entries of the form $a_{ii}$. In the following example, the asterisks form the principal diagonal:

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_31_4.png)

- 3. A matrix is **square** if it has the same number of rows as columns. An example of a $3 \times 3$ square matrix is

$$
\begin{bmatrix}
1 & 2 & 3 \\
2 & 1 & 3 \\
3 & 1 & 2
\end{bmatrix}
$$

- 4. A **diagonal** matrix is a square matrix with the property that every entry off the diagonal is zero. Formally, $a_{ij} = 0$ for $i \neq j$. An example of a $3 \times 3$ diagonal matrix is

$$
\begin{bmatrix}
1 & 0 & 0 \\
0 & -1 & 0 \\
0 & 0 & 2
\end{bmatrix}
$$

- 5. The **identity** matrix, written $I_n$ is an $n \times n$ diagonal matrix with 1's on the diagonal. Formally,
$$a_{ij} = \begin{cases} 0, & \text{if } i \neq j \\ 1, & \text{if } i = j \end{cases}$$

The $3 \times 3$ identity matrix is
$$I_3 = \begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}$$

- 6. A **scalar** matrix is any matrix of the form $aI_n$ where $a$ is a scalar. An example of a $3 \times 3$ scalar matrix is
$$
\begin{bmatrix}
-2 & 0 & 0 \\
0 & -2 & 0 \\
0 & 0 & -2
\end{bmatrix} = -2I_3.
$$

- 7. An **upper triangular** matrix is a square matrix with 0's below the diagonal. Formally, $a_{ij} = 0$ if $i > j$. An example of a $3 \times 3$ upper triangular matrix is
$$
\begin{bmatrix}
1 & -2 & 4 \\
0 & -1 & 0 \\
0 & 0 & 2
\end{bmatrix}
$$

- 8. A **lower triangular** matrix is a square matrix with 0's above the diagonal. Formally, $a_{ij} = 0$ if $i < j$. An example of a $3 \times 3$ lower triangular matrix is
$$
\begin{bmatrix}
1 & 0 & 0 \\
4 & -1 & 0 \\
-1 & 5 & 2
\end{bmatrix}
$$

- 9. The transpose of an $m \times n$ matrix $A$, written $A^T$, is an $n \times m$ matrix with the property that its $i$th entry is the $j$th entry of $A$. Formally, if $A = [a_{ij}]$ and $A^T = [b_{ij}]$, then $b_{ij} = a_{ji}$ for all $i$ and $j$. Some examples of taking the transpose of a matrix are

$$\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}^T = \begin{bmatrix} 1 & 4 & 7 \\ 2 & 5 & 8 \\ 3 & 6 & 9 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 2 & 3 & 1 \\ 4 & 5 & 6 & 3 \\ 7 & 8 & 9 & 2 \end{bmatrix}^T = \begin{bmatrix} 1 & 4 & 7 \\ 2 & 5 & 8 \\ 3 & 6 & 9 \\ 1 & 3 & 2 \end{bmatrix}.$$

- 10. A symmetric matrix $A$ has the property that $A^T = A$. Formally, $a_{ij} = a_{ji}$ for all $i$ and $j$. Note that this definition implicitly requires that $A$ be a square matrix. An example of a $3 \times 3$ symmetric matrix is

$$\begin{bmatrix} 1 & -2 & 4 \\ -2 & -1 & 0 \\ 4 & 0 & 2 \end{bmatrix}.$$

- 11. A skew symmetric matrix $A$ has the property that $A^T = -A$. Formally, $a_{ij} = -a_{ji}$ for all $i$ and $j$. Note that this definition also requires $A$ to be a square matrix. Furthermore, one can easily show that such a matrix must have 0's on the diagonal. An example of a $3 \times 3$ skew symmetric matrix is

$$\begin{bmatrix} 0 & 1 & -2 \\ -1 & 0 & 3 \\ 2 & -3 & 0 \end{bmatrix}.$$

We list below some basic properties of transposition:

### Theorem 1.5
If $A, B \in M_{mn}$ and $a$ is a scalar, then

- i. $(A^T)^T = A.$
- ii. $(A + B)^T = A^T + B^T.$
- iii. $(aA)^T = aA^T.$

### Proof 1.6
We prove iii. and leave the rest as exercises. Set $A = [a_{ij}]$. Then

$(aA)^T = [aa_{ij}]^T = [aa_{ji}] = a[a_{ji}] = aA^T.$
