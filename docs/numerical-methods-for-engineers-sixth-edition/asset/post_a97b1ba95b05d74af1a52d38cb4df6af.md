
### Solution.

- (a) Without scaling, forward elimination is applied to give

```
2x1 + 100,000x2 = 100,000
-50,000x2 = -50,000
```

which can be solved by back substitution for

```
x2 = 1.00
x1 = 0.00
```

Although x2 is correct, x1 is 100 percent in error because of round-off.

- (b) Scaling transforms the original equations to

```
0.00002x1 + x2 = 1
x1 + x2 = 2
```

Therefore, the rows should be pivoted to put the greatest value on the diagonal.

```
x1 + x2 = 2
0.00002x1 + x2 = 1
```

Forward elimination yields

```
x1 + x2 = 2
x2 = 1.00
```

which can be solved for

```
x2 = 1
x1 = 1
```

Thus, scaling leads to the correct answer.

- (c) The scaled coefficients indicate that pivoting is necessary. We therefore pivot but retain the original coefficients to give

```
x1 + x2 = 2
2x1 + 100,000x2 = 100,000
```

Forward elimination yields

```
x1 + x2 = 2
100,000x2 = 100,000
```

which can be solved for the correct answer: x1 = x2 = 1. Thus, scaling was useful in determining whether pivoting was necessary, but the equations themselves did not require scaling to arrive at a correct result.

SUB Gauss (a, b, n, x, tol, er)
DIMENSION s(n)
er = 0
DOFOR i = 1, n
  s(i) = ABS(a(i,i))
  DOFOR j = 2, n
    IF ABS(a(i,j)) > s(i) THEN s(i) = ABS(a(i,j))
  END DO
END DO
CALL Eliminate(a, s, n, b, tol, er)
IF er = -1 THEN
  CALL Substitute(a, n, b, x)
END IF
END Gauss

SUB Pivot (a, b, s, n, k)
  p = k
  big = ABS(a(k,k)/s(k))
  DOFOR ii = k + 1, n
    dummy = ABS(a(ii,k)/s(ii))
    IF dummy > big THEN
      big = dummy
      p = ii
    END IF
  END DO
  IF p <> k THEN
    DOFOR jj = k, n
      dummy = a(k,jj)
      a(k,jj) = a(p,jj)
      a(p,jj) = dummy
    END DO
    dummy = b_p
    b_p = b_k
    b_k = dummy
    dummy = s_p
    s_p = s_k
    s_k = dummy
  END IF
END pivot

SUB Eliminate (a, s, n, b, tol, er)
  DOFOR k = 1, n - 1
    CALL Pivot (a, b, s, n, k)
    IF ABS (a(k,k)/s(k)) < tol THEN
      er = -1
      EXIT DO
    END IF
    DOFOR i = k + 1, n
      factor = a(i,k)/a(k,k)
      DOFOR j = k + 1, n
        a(i,j) = a(i,j) - factor*a(k,j)
      END DO
      b(i) = b(i) - factor * b_k
    END DO
  END DO
  IF ABS(a(n,n)/s(n)) < tol THEN er = -1
END Eliminate

SUB Substitute (a, n, b, x)
  x_n = b_n/a_n,n
  DOFOR i = n - 1, 1, -1
    sum = 0
    DOFOR j = i + 1, n
      sum = sum + a(i,j) * x_j
    END DO
    x_i = (b_i - sum) / a_n,n
  END DO
END Substitute

### FIGURE 9.6
Pseudocode to implement Gauss elimination with partial pivoting.

As in the previous example, scaling has utility in minimizing round-off. However, it should be noted that scaling itself also leads to round-off. For example, given the equation

2x_1 + 300,000x_2 = 1

and using three significant figures, scaling leads to

0.00000667x_1 + x_2 = 0.00000333

Thus, scaling introduces a round-off error to the first coefficient and the right-hand-side constant. For this reason, it is sometimes suggested that scaling should be employed only as in part (c) of the preceding example. That is, it is used to calculate scaled values for the coefficients solely as a criterion for pivoting, but the original coefficient values are retained for the actual elimination and substitution computations. This involves a trade-off if the determinant is being calculated as part of the program. That is, the resulting determinant will be unscaled. However, because many applications of Gauss elimination do not require determinant evaluation, it is the most common approach and will be used in the algorithm in the next section.

## 9.4.4 Computer Algorithm for Gauss Elimination

The algorithms from Figs. 9.4 and 9.5 can now be combined into a larger algorithm to implement the entire Gauss elimination algorithm. Figure 9.6 shows an algorithm for a general subroutine to implement Gauss elimination.

Note that the program includes modules for the three primary operations of the Gauss elimination algorithm: forward elimination, back substitution, and pivoting. In addition, there are several aspects of the code that differ and represent improvements over the pseudocodes from Figs. 9.4 and 9.5. These are:

- The equations are not scaled, but scaled values of the elements are used to determine whether pivoting is to be implemented.

- The diagonal term is monitored during the pivoting phase to detect near-zero occurrences in order to flag singular systems. If it passes back a value of $er = -1$, a singular matrix has been detected and the computation should be terminated. A parameter $tol$ is set by the user to a small number in order to detect near-zero occurrences.

## EXAMPLE 9.11 Solution of Linear Algebraic Equations Using the Computer

### Problem Statement.
A computer program to solve linear algebraic equations such as one based on Fig. 9.6 can be used to solve a problem associated with the falling parachutist example discussed in Chap. 1. Suppose that a team of three parachutists is connected by a weightless cord while free-falling at a velocity of 5 m/s (Fig. 9.7). Calculate the tension in each section of cord and the acceleration of the team, given the following:

![](img/fc7b42e05f5134f23c6670046af93d32_287_0.png)

![](img/fc7b42e05f5134f23c6670046af93d32_287_1.png)

### FIGURE 9.8 Free-body diagrams for each of the three falling parachutists.

| Parachutist | Mass, kg | Drag Coefficient, kg/s |
|---|---|---|
| 1 | 70 | 10 |
| 2 | 60 | 14 |
| 3 | 40 | 17 |

![](img/fc7b42e05f5134f23c6670046af93d32_287_2.png)

![](img/fc7b42e05f5134f23c6670046af93d32_287_3.png)

### FIGURE 9.7 Three parachutists free-falling while connected by weightless cords.

### Solution.
Free-body diagrams for each of the parachutists are depicted in Fig. 9.8. Summing the forces in the vertical direction and using Newton's second law gives a set of three simultaneous linear equations:
$m_1g - T - c_1v = m_1a$
$m_2g + T - c_2v - R = m_2a$
$m_3g - c_3v + R = m_3a$

These equations have three unknowns: $a$, $T$, and $R$. After substituting the known values, the equations can be expressed in matrix form as ($g = 9.8 \text{ m/s}^2$),
$$
\begin{bmatrix}
70 & 1 & 0 \
60 & -1 & 1 \
40 & 0 & -1
\end{bmatrix}
\begin{Bmatrix}
a \
T \
R
\end{Bmatrix}
=
\begin{Bmatrix}
636 \
518 \
307
\end{Bmatrix}
$$

This system can be solved using your own software. The result is $a = 8.5941 \text{ m/s}^2$; $T = 34.4118 \text{ N}$; and $R = 36.7647 \text{ N}.

## 9.5 COMPLEX SYSTEMS

In some problems, it is possible to obtain a complex system of equations

```
[C]{Z} = {W}
```

where

```
[C] = [A] + i[B]
{Z} = {X} + i{Y}
{W} = {U} + i{V}
```

where \( i = \sqrt{-1} \).

The most straightforward way to solve such a system is to employ one of the algorithms described in this part of the book, but replace all real operations with complex ones. Of course, this is only possible for those languages, such as Fortran, that allow complex variables.

For languages that do not permit the declaration of complex variables, it is possible to write a code to convert real to complex operations. However, this is not a trivial task. An alternative is to convert the complex system into an equivalent one dealing with real variables. This can be done by substituting Eq. (9.28) into Eq. (9.27) and equating real and complex parts of the resulting equation to yield

```
[A]{X} - [B]{Y} = {U}
```

and

```
[B]{X} + [A]{Y} = {V}
```

Thus, the system of \( n \) complex equations is converted to a set of \( 2n \) real ones. This means that storage and execution time will be increased significantly. Consequently, a trade-off exists regarding this option. If you evaluate complex systems infrequently, it is preferable to use Eqs. (9.29) and (9.30) because of their convenience. However, if you use them often and desire to employ a language that does not allow complex data types, it may be worth the up-front programming effort to write a customized equation solver that converts real to complex operations.

## 9.6 NONLINEAR SYSTEMS OF EQUATIONS

Recall that at the end of Chap. 6 we presented an approach to solve two nonlinear equations with two unknowns. This approach can be extended to the general case of solving \( n \) simultaneous nonlinear equations.

```
f_1(x_1, x_2, ..., x_n) = 0
f_2(x_1, x_2, ..., x_n) = 0
.
.
.
f_n(x_1, x_2, ..., x_n) = 0
```
