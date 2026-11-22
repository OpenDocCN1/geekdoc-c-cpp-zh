
$$ A_3 = \begin{vmatrix} 0.5 & 1 \\ 0.1 & 0.3 \end{vmatrix} = 0.5(0.3) - 1(0.1) = 0.05 $$

These can be used to evaluate the determinant, as in [Eq. (9.4)]

$$ D = 0.3(-0.07) - 0.52(0.06) + 1(0.05) = -0.0022 $$

Applying Eq. (9.5), the solution is

$$ x_1 = \frac{\begin{vmatrix} -0.01 & 0.52 & 1 \\ 0.67 & 1 & 1.9 \\ -0.44 & 0.3 & 0.5 \end{vmatrix}}{-0.0022} = \frac{0.03278}{-0.0022} = -14.9 $$

$$ x_2 = \frac{\begin{vmatrix} 0.3 & -0.01 & 1 \\ 0.5 & 0.67 & 1.9 \\ 0.1 & -0.044 & 0.5 \end{vmatrix}}{-0.0022} = \frac{0.0649}{-0.0022} = -29.5 $$

$$ x_3 = \frac{\begin{vmatrix} 0.3 & 0.52 & -0.01 \\ 0.5 & 1 & 0.67 \\ 0.1 & 0.3 & -0.44 \end{vmatrix}}{-0.0022} = \frac{-0.04356}{-0.0022} = 19.8 $$

For more than three equations, Cramer's rule becomes impractical because, as the number of equations increases, the determinants are time consuming to evaluate by hand (or by computer). Consequently, more efficient alternatives are used. Some of these alternatives are based on the last noncomputer solution technique covered in the next section—the elimination of unknowns.

## 9.1.3 The Elimination of Unknowns

The elimination of unknowns by combining equations is an algebraic approach that can be illustrated for a set of two equations:

$$ a_{11}x_1 + a_{12}x_2 = b_1 \quad (9.6) $$

$$ a_{21}x_1 + a_{22}x_2 = b_2 \quad (9.7) $$

The basic strategy is to multiply the equations by constants so that one of the unknowns will be eliminated when the two equations are combined. The result is a single equation that can be solved for the remaining unknown. This value can then be substituted into either of the original equations to compute the other variable.

For example, Eq. (9.6) might be multiplied by $a_{21}$ and Eq. (9.7) by $a_{11}$ to give

$$ a_{21}a_{11}x_1 + a_{12}a_{21}x_2 = b_1a_{21} \quad (9.8) $$

$$ a_{21}a_{11}x_1 + a_{22}a_{11}x_2 = b_2a_{11} \quad (9.9) $$

Subtracting Eq. (9.8) from Eq. (9.9) will, therefore, eliminate the $x_1$ term from the equations to yield

$$ (a_{22}a_{11} - a_{12}a_{21})x_2 = b_2a_{11} - b_1a_{21} $$

which can be solved for

$$ x_2 = \frac{a_{11}b_2 - a_{21}b_1}{a_{11}a_{22} - a_{12}a_{21}} \quad (9.10) $$

Equation (9.10) can then be substituted into Eq. (9.6), which can be solved for

$$ x_1 = \frac{a_{22}b_1 - a_{12}b_2}{a_{11}a_{22} - a_{12}a_{21}} \quad (9.11) $$

Notice that Eqs. (9.10) and (9.11) follow directly from Cramer's rule, which states

$$ x_1 = \begin{vmatrix} b_1 & a_{12} \\ b_2 & a_{22} \end{vmatrix} / \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix} = \frac{b_1a_{22} - a_{12}b_2}{a_{11}a_{22} - a_{12}a_{21}} $$

$$ x_2 = \begin{vmatrix} a_{11} & b_1 \\ a_{21} & b_2 \end{vmatrix} / \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix} = \frac{a_{11}b_2 - b_1a_{21}}{a_{11}a_{22} - a_{12}a_{21}} $$

## EXAMPLE 9.4 Elimination of Unknowns

Problem Statement. Use the elimination of unknowns to solve (recall Example 9.1)

- $3x_1 + 2x_2 = 18$
- $-x_1 + 2x_2 = 2$

Solution. Using Eqs. (9.11) and (9.10),

$$ x_1 = \frac{2(18) - 2(2)}{3(2) - 2(-1)} = 4 $$

$$ x_2 = \frac{3(2) - (-1)18}{3(2) - 2(-1)} = 3 $$

which is consistent with our graphical solution (Fig. 9.1).

The elimination of unknowns can be extended to systems with more than two or three equations. However, the numerous calculations that are required for larger systems make the method extremely tedious to implement by hand. However, as described in the next section, the technique can be formalized and readily programmed for the computer.

## 9.2 NAIVE GAUSS ELIMINATION

In the previous section, the elimination of unknowns was used to solve a pair of simultaneous equations. The procedure consisted of two steps:

1. The equations were manipulated to eliminate one of the unknowns from the equations. The result of this elimination step was that we had one equation with one unknown.
2. Consequently, this equation could be solved directly and the result back-substituted into one of the original equations to solve for the remaining unknown.

This basic approach can be extended to large sets of equations by developing a systematic scheme or algorithm to eliminate unknowns and to back-substitute. Gauss elimination is the most basic of these schemes.

This section includes the systematic techniques for forward elimination and back substitution that comprise Gauss elimination. Although these techniques are ideally suited for implementation on computers, some modifications will be required to obtain a reliable algorithm. In particular, the computer program must avoid division by zero. The following method is called “naive” Gauss elimination because it does not avoid this problem. Subsequent sections will deal with the additional features required for an effective computer program.

The approach is designed to solve a general set of n equations:

```
a_{11}x_1 + a_{12}x_2 + a_{13}x_3 + \cdots + a_{1n}x_n = b_1 \qquad (9.12a)
a_{21}x_1 + a_{22}x_2 + a_{23}x_3 + \cdots + a_{2n}x_n = b_2 \qquad (9.12b)
\vdots
a_{n1}x_1 + a_{n2}x_2 + a_{n3}x_3 + \cdots + a_{nn}x_n = b_n \qquad (9.12c)
```

As was the case with the solution of two equations, the technique for n equations consists of two phases: elimination of unknowns and solution through back substitution.

Forward Elimination of Unknowns. The first phase is designed to reduce the set of equations to an upper triangular system (Fig. 9.3). The initial step will be to eliminate the first unknown, x1, from the second through the nth equations. To do this, multiply Eq. (9.12a) by a21/a11 to give

```
a_{21}x_1 + \frac{a_{21}}{a_{11}}a_{12}x_2 + \cdots + \frac{a_{21}}{a_{11}}a_{1n}x_n = \frac{a_{21}}{a_{11}}b_1 \qquad (9.13)
```

Now, this equation can be subtracted from Eq. (9.12b) to give

```
\left(a_{22} - \frac{a_{21}}{a_{11}}a_{12}\right)x_2 + \cdots + \left(a_{2n} - \frac{a_{21}}{a_{11}}a_{1n}\right)x_n = b_2 - \frac{a_{21}}{a_{11}}b_1
```

or

```
a'_{22}x_2 + \cdots + a'_{2n}x_n = b'_2
```

where the prime indicates that the elements have been changed from their original values.

The procedure is then repeated for the remaining equations. For instance, Eq. (9.12a) can be multiplied by a31/a11 and the result subtracted from the third equation. Repeating

![](img/fc7b42e05f5134f23c6670046af93d32_270_0.png)

FIGURE 9.3 The two phases of Gauss elimination: forward elimination and back substitution. The primes indicate the number of times that the coefficients and constants have been modified.

the procedure for the remaining equations results in the following modified system:

```
a11x1 + a12x2 + a13x3 + ⋯ + a1nxn = b1 (9.14a)
a′22x2 + a′23x3 + ⋯ + a′2nxn = b′2 (9.14b)
a′′33x3 + ⋯ + a′′3nxn = b′3 (9.14c)
⋮
a′′nnxn = b′n (9.14d)
```

For the foregoing steps, Eq. (9.12a) is called the pivot equation and a11 is called the pivot coefficient or element. Note that the process of multiplying the first row by a21/a11 is equivalent to dividing it by a11 and multiplying it by a21. Sometimes the division operation is referred to as normalization. We make this distinction because a zero pivot element can interfere with normalization by causing a division by zero. We will return to this important issue after we complete the description of naive Gauss elimination.

Now repeat the above to eliminate the second unknown from Eq. (9.14c) through (9.14d). To do this multiply Eq. (9.14b) by a′32/a′22 and subtract the result from Eq. (9.14c). Perform a similar elimination for the remaining equations to yield

```
a11x1 + a12x2 + a13x3 + ⋯ + a1nxn = b1
a′22x2 + a′23x3 + ⋯ + a′2nxn = b′2
a′′33x3 + ⋯ + a′′3nxn = b′′3
⋮
a′′nnxn = b′′n
```

where the double prime indicates that the elements have been modified twice.

The procedure can be continued using the remaining pivot equations. The final manipulation in the sequence is to use the (n – 1)th equation to eliminate the xn–1 term from the nth equation. At this point, the system will have been transformed to an upper triangular system (recall Box PT3.1):

```
a_{11}x_1 + a_{12}x_2 + a_{13}x_3 + \cdots + a_{1n}x_n = b_1 \\
a'_{22}x_2 + a'_{23}x_3 + \cdots + a'_{2n}x_n = b'_2 \\
a''_{33}x_3 + \cdots + a''_{3n}x_n = b''_3 \\
\vdots \\
a^{(n-1)}_{nn}x_n = b^{(n-1)}_n
```

Pseudocode to implement forward elimination is presented in Fig. 9.4a. Notice that three nested loops provide a concise representation of the process. The outer loop moves down the matrix from one pivot row to the next. The middle loop moves below the pivot row to each of the subsequent rows where elimination is to take place. Finally, the innermost loop progresses across the columns to eliminate or transform the elements of a particular row.

### Back Substitution

Equation (9.15d) can now be solved for xn:

```
x_n = \frac{b^{(n-1)}_n}{a^{(n-1)}_{nn}}
```

This result can be back-substituted into the (n – 1)th equation to solve for xn–1. The procedure, which is repeated to evaluate the remaining x’s, can be represented by the following formula:

```
x_i = \frac{b^{(i-1)}_i - \sum_{j=i+1}^{n} a^{(i-1)}_{ij} x_j}{a^{(i-1)}_{ii}} \quad \text{for} \quad i = n - 1, n - 2, \dots, 1
```

![](img/fc7b42e05f5134f23c6670046af93d32_271_0.png)
