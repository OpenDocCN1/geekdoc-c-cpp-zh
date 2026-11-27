Solution. This is clear from the formula

$$ \sin^2 x + \cos^2 x = 1 $$

Theorem 1.1 states that for each $m$ and $n$, $M(m, n)$ is a vector space. The set of all possible matrices is not a vector space, at least under the usual rules of addition and scalar multiplication. This is because we cannot add matrices unless they are the same size: for example, we cannot add a $2 \times 2$ matrix to a $2 \times 3$ matrix. Thus, our “rule of addition” is not valid for all matrices.

At the moment, the $M(m,n)$ spaces, along with $F(\mathbb{R})$, are the only vector spaces we know. This will change in Section 1.5 where we describe the concept of “subspace” of a vector space. However, if we say that something is “true for all vector spaces,” we are implicitly stating that it can be proved solely on the basis of the vector space properties. Thus, the property that $0A = 0$ is true for all vector spaces. Another important vector space property is the following. The proof (which _must_ use only the vector space properties or their consequences) is left as an exercise.

# **Proposition 1.2** Let $X$ be an element of a vector space $V$. Then $(-1)X = -X$.

Before ending this section, we need to make a comment concerning notation. Writing column vectors takes considerable text space. There is a handy space-saving notation that we shall use often. Let $A$ be an $m \times n$ matrix. The “main diagonal” of $A$ refers to the entries of the form $a_{ii}$. (Note that all these entries lie on a diagonal line starting at the upper left-hand corner of $A$.) If we flip $A$ along its main diagonal, we obtain an $n \times m$ matrix, which is denoted $A'$ and called the **transpose** of $A$. Mathematically, $A'$ is the $n \times m$ matrix $[b_{ij}]$ defined by the formula

$$ b_{ij} = a_{ji} $$

Thus if

```
$$ A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}, \text{ then } A' = \begin{bmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{bmatrix} $$
```

Notice that the columns of $A$ become rows in $A'$. Thus, $[2, 3, -4, 10]'$ is a space efficient way of writing the column vector

```
$$ \begin{bmatrix} 2 \\ 3 \\ -4 \\ 10 \end{bmatrix} $$
```

**Remark.** The reader will discover in later sections that the transpose of a matrix has importance far beyond typographical convenience.