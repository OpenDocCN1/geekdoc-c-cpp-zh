
![](img/fc7b42e05f5134f23c6670046af93d32_297_0.png)

FIGURE 10.1 The steps in LU decomposition.

## 10.1.2 LU Decomposition Version of Gauss Elimination

Although it might appear at face value to be unrelated to LU decomposition, Gauss elimination can be used to decompose [A] into [L] and [U]. This can be easily seen for [U], which is a direct product of the forward elimination. Recall that the forward-elimination step is intended to reduce the original coefficient matrix [A] to the form

```
[U] = \begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & 0 & a''_{33} \end{bmatrix}
```

which is in the desired upper triangular format.

Though it might not be as apparent, the matrix [L] is also produced during the step. This can be readily illustrated for a three-equation system.

```
\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} b_1 \\ b_2 \\ b_3 \end{Bmatrix}
```

The first step in Gauss elimination is to multiply row 1 by the factor [recall Eq. (9.13)]

```
f_{21} = \frac{a_{21}}{a_{11}}
```

and subtract the result from the second row to eliminate a_{21}. Similarly, row 1 is multiplied by

```
f_{31} = \frac{a_{31}}{a_{11}}
```

and the result subtracted from the third row to eliminate \(a_{31}\). The final step is to multiply the modified second row by

\(f_{32} = \frac{a'_{32}}{a'_{22}}\)

and subtract the result from the third row to eliminate \(a'_{32}\).

Now suppose that we merely perform all these manipulations on the matrix [A]. Clearly, if we do not want to change the equation, we also have to do the same to the right-hand side {B}. But there is absolutely no reason that we have to perform the manipulations simultaneously. Thus, we could save the f's and manipulate {B} later.

Where do we store the factors \(f_{21}\), \(f_{31}\), and \(f_{32}\)? Recall that the whole idea behind the elimination was to create zeros in \(a_{21}\), \(a_{31}\), and \(a_{32}\). Thus, we can store \(f_{21}\) in \(a_{21}\), \(f_{31}\) in \(a_{31}\), and \(f_{32}\) in \(a_{32}\). After elimination, the [A] matrix can therefore be written as

\(\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ f_{21} & a'_{22} & a'_{23} \\ f_{31} & f_{32} & a''_{33} \end{bmatrix}\)

This matrix, in fact, represents an efficient storage of the LU decomposition of [A],

\([A] \rightarrow [L][U]\)

where

\([U] = \begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & 0 & a''_{33} \end{bmatrix}\)

and

\([L] = \begin{bmatrix} 1 & 0 & 0 \\ f_{21} & 1 & 0 \\ f_{31} & f_{32} & 1 \end{bmatrix}\)

The following example confirms that \([A] = [L][U]\).

### EXAMPLE 10.1 LU Decomposition with Gauss Elimination

Problem Statement. Derive an LU decomposition based on the Gauss elimination performed in Example 9.5.

Solution. In Example 9.5, we solved the matrix

\([A] = \begin{bmatrix} 3 & -0.1 & -0.2 \\ 0.1 & 7 & -0.3 \\ 0.3 & -0.2 & 10 \end{bmatrix}\)

After forward elimination, the following upper triangular matrix was obtained:

\([U] = \begin{bmatrix} 3 & -0.1 & -0.2 \\ 0 & 7.00333 & -0.293333 \\ 0 & 0 & 10.0120 \end{bmatrix}\)

The factors employed to obtain the upper triangular matrix can be assembled into a lower triangular matrix. The elements $a_{21}$ and $a_{31}$ were eliminated by using the factors

$f_{21} = \frac{0.1}{3} = 0.03333333 \quad f_{31} = \frac{0.3}{3} = 0.1000000$

and the element $a'_{32}$ was eliminated by using the factor

$f_{32} = \frac{-0.19}{7.003333} = -0.0271300$

Thus, the lower triangular matrix is

[L] = 
| 1 | 0 | 0 |
|---|---|---|
| 0.0333333 | 1 | 0 |
| 0.100000 | -0.0271300 | 1 |

Consequently, the LU decomposition is

$[A] = [L][U] = \begin{bmatrix} 1 & 0 & 0 \\ 0.0333333 & 1 & 0 \\ 0.100000 & -0.0271300 & 1 \end{bmatrix} \begin{bmatrix} 3 & -0.1 & -0.2 \\ 0 & 7.00333 & -0.293333 \\ 0 & 0 & 10.0120 \end{bmatrix}$

This result can be verified by performing the multiplication of $[L][U]$ to give

[L][U] = 
| 3 | -0.1 | -0.2 |
|---|---|---|
| 0.0999999 | 7 | -0.3 |
| 0.3 | -0.2 | 9.99996 |

where the minor discrepancies are due to round-off.

The following is pseudocode for a subroutine to implement the decomposition phase:

```
SUB Decompose (a, n)
DOFOR k = 1, n - 1
    DOFOR j = k + 1, n
        factor = a_{j,k}/a_{k,k}
        a_{j,k} = factor
        DOFOR i = k + 1, n
            a_{i,j} = a_{i,j} - factor * a_{k,j}
        END DO
    END DO
END DO
END Decompose
```

Notice that this algorithm is “naive” in the sense that pivoting is not included. This feature will be added later when we develop the full algorithm for LU decomposition.

After the matrix is decomposed, a solution can be generated for a particular right-hand-side vector {B}. This is done in two steps. First, a forward-substitution step is executed by solving Eq. (10.8) for {D}. It is important to recognize that this merely amounts to performing the elimination manipulations on {B}. Thus, at the end of this step, the right-hand side will be in the same state that it would have been had we performed forward manipulation on [A] and {B} simultaneously.

The forward-substitution step can be represented concisely as

$$d_i = b_i - \sum_{j=1}^{i-1} a_{ij} d_j \quad \text{for } i = 2, 3, \dots, n$$ (10.12)

The second step then merely amounts to implementing back substitution, as in Eq. (10.4). Again, it is important to recognize that this is identical to the back-substitution phase of conventional Gauss elimination. Thus, in a fashion similar to Eqs. (9.16) and (9.17), the back-substitution step can be represented concisely as

$$x_n = d_n / a_{nn}$$ (10.13)

$$x_i = \frac{d_i - \sum_{j=i+1}^{n} a_{ij} x_j}{a_{ii}} \quad \text{for } i = n-1, n-2, \dots, 1$$ (10.14)

### EXAMPLE 10.2 The Substitution Steps

Problem Statement. Complete the problem initiated in Example 10.1 by generating the final solution with forward and back substitution.

Solution. As stated above, the intent of forward substitution is to impose the elimination manipulations, that we had formerly applied to [A], on the right-hand-side vector {B}. Recall that the system being solved in Example 9.5 was

$$\begin{bmatrix} 3 & -0.1 & -0.2 \\ 0.1 & 7 & -0.3 \\ 0.3 & -0.2 & 10 \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} 7.85 \\ -19.3 \\ 71.4 \end{Bmatrix}$$

and that the forward-elimination phase of conventional Gauss elimination resulted in

$$\begin{bmatrix} 3 & -0.1 & -0.2 \\ 0 & 7.00333 & -0.293333 \\ 0 & 0 & 10.0120 \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} 7.85 \\ -19.5617 \\ 70.0843 \end{Bmatrix}$$ (E10.2.1)

The forward-substitution phase is implemented by applying Eq. (10.7) to our problem,

$$\begin{bmatrix} 1 & 0 & 0 \\ 0.0333333 & 1 & 0 \\ 0.100000 & -0.0271300 & 1 \end{bmatrix} \begin{Bmatrix} d_1 \\ d_2 \\ d_3 \end{Bmatrix} = \begin{Bmatrix} 7.85 \\ -19.3 \\ 71.4 \end{Bmatrix}$$

or multiplying out the left-hand side,

$$d_1 = 7.85$$
$$0.0333333d_1 + d_2 = -19.3$$
$$0.1d_1 - 0.02713d_2 + d_3 = 71.4$$

We can solve the first equation for d1,

d1 = 7.85

which can be substituted into the second equation to solve for

d2 = -19.3 - 0.0333333(7.85) = -19.5617

Both d1 and d2 can be substituted into the third equation to give

d3 = 71.4 - 0.1(7.85) + 0.02713(-19.5617) = 70.0843

Thus,

{D} = 
| 7.85 |
| -19.5617 |
| 70.0843 |

which is identical to the right-hand side of Eq. (E10.2.1).

This result can then be substituted into Eq. (10.4), [U]{X} = {D}, to give

$$
\begin{bmatrix}
3 & -0.1 & -0.2 \\
0 & 7.00333 & -0.293333 \\
0 & 0 & 10.0120
\end{bmatrix}
\begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix}
=
\begin{Bmatrix} 7.85 \\ -19.5617 \\ 70.0843 \end{Bmatrix}
$$

which can be solved by back substitution (see Example 9.5 for details) for the final solution,

{X} = 
| 3 |
| -2.5 |
| 7.00003 |

The following is pseudocode for a subroutine to implement both substitution phases:

```
SUB Substitute (a, n, b, x)
'forward substitution
DOFOR i = 2, n
    sum = bi
    DOFOR j = 1, i - 1
        sum = sum - aij * bj
    END DO
    bi = sum
END DO
'back substitution
xn = bn/ann
DOFOR i = n - 1, 1, -1
    sum = 0
    DOFOR j = i + 1, n
        sum = sum + aij * xj
    END DO
    xi = (bi - sum)/aii
END DO
END Substitute
```
