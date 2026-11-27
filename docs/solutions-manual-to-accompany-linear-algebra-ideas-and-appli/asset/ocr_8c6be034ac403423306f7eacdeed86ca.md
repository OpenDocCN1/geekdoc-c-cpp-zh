Each of these \(3 \times 3\) determinants is zero. For example,

```
\(\begin{vmatrix} 6 & 7 & 8 \\ 10 & 11 & 12 \\ 14 & 15 & 16 \end{vmatrix} = 6 \begin{vmatrix} 11 & 12 \\ 15 & 16 \end{vmatrix} - 7 \begin{vmatrix} 10 & 12 \\ 14 & 16 \end{vmatrix} + 8 \begin{vmatrix} 10 & 11 \\ 14 & 15 \end{vmatrix}\)
\(= 6[(11 \cdot 16) - (15 \cdot 12)] - 7[(10 \cdot 16) - (14 \cdot 12)] + 8[(10 \cdot 15) - (11 \cdot 14)]\)
\(= 0\)
```

Thus, the answer is zero.

Formula (4.3) makes it appear that the first row plays a special role in computing determinants. This is not the case due to the following **row interchange property** that is proved at the end of this section.

**Theorem 4.1 (Row Interchange Property).** Let \(A\) be an \(n \times n\) matrix and suppose \(B\) is obtained by interchanging two rows of \(A\). Then \(\det B = -\det A\).

Thus, for example,

```
\(\begin{vmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{vmatrix} = - \begin{vmatrix} 9 & 10 & 11 \\ 6 & 7 & 8 \\ 12 & 13 & 14 \end{vmatrix}\)
\(= - \left( 9 \begin{vmatrix} 7 & 8 \\ 13 & 14 \end{vmatrix} - 10 \begin{vmatrix} 6 & 8 \\ 12 & 14 \end{vmatrix} + 11 \begin{vmatrix} 6 & 7 \\ 12 & 13 \end{vmatrix} \right) \quad (4.4)\)
```

which works out to be 0 as before.

The last line of equation (4.4) is the negative of the result of applying the expansion process for the determinant to the second row:

```
\(9 \det \begin{bmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{bmatrix} - 10 \det \begin{bmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{bmatrix} + 11 \det \begin{bmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{bmatrix}\)
```

The row interchange property can be used to prove that in the general case, if we expand along any even-numbered row, we get the negative of the determinant.

The row interchange property also implies that if we expand along an odd-numbered row, we get the determinant:

```
\(\begin{vmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{vmatrix} = 12 \begin{vmatrix} 7 & 8 \\ 10 & 11 \end{vmatrix} - 13 \begin{vmatrix} 6 & 8 \\ 9 & 11 \end{vmatrix} + 14 \begin{vmatrix} 6 & 7 \\ 9 & 10 \end{vmatrix}\)
```