If the dimensions of the matrices are suitable, matrix multiplication is associative. ([A][B])[C] = [A]([B][C]) and distributive, ([A]([B] + [C]) = [A][B] + [A][C] or ([A] + [B])[C] = [A][C] + [B][C] However, multiplication is not generally commutative: ([A][B] ≠ [B][A] That is, the order of multiplication is important.

Figure PT3.4 shows pseudocode to multiply an n by m matrix [A], by an m by l matrix [B], and store the result in an n by l matrix [C]. Notice that, instead of the inner product being directly accumulated in [C], it is collected in a temporary variable, sum. This is done for two reasons. First, it is a bit more efficient, because the computer need determine the location of c_ij only n x l times rather than n x l x m times. Second, the precision of the multiplication can be greatly improved by declaring sum as a double precision variable (recall the discussion of inner products in Sec. 3.4.2).

Although multiplication is possible, matrix division is not a defined operation. However, if a matrix [A] is square and nonsingular, there is another matrix [A]^-1, called the inverse of [A], for which ([A][A]^-1 = [A]^-1[A] = [I] (PT3.3)

Thus, the multiplication of a matrix by the inverse is analogous to division, in the sense that a number divided by itself is equal to 1. That is, multiplication of a matrix by its inverse leads to the identity matrix (recall Box PT3.1).

The inverse of a two-dimensional square matrix can be represented simply by

```
[A]^-1 = \frac{1}{a_{11}a_{22} - a_{12}a_{21}} \begin{bmatrix} a_{22} & -a_{12} \\ -a_{21} & a_{11} \end{bmatrix} (PT3.4)
```

```
FIGURE PT3.4
SUBROUTINE Mmult( a, b, c, m, n, l )
DOFOR i = 1, n
DOFOR j = 1, l
    sum = 0,
    DOFOR k = 1, m
        sum = sum + a(i,k) · b(k,j)
    END DO
    c(i,j) = sum
END DO
END DO
```