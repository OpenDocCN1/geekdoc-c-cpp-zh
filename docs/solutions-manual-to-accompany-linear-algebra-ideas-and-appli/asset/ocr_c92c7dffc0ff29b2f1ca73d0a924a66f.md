It is also common to denote the determinant of a matrix by replacing the square brackets with straight lines. Thus, we define

$$egin{vmatrix} a & b \ c & d \end{vmatrix} = ad - cb$$ (4.1)

In Section 4.3, we give a formula for the inverse of the general $n \times n$ matrix $A$ that has the form

$$A^{-1} = \frac{1}{\delta} B$$

where $\delta$ is a number that, once again, is called the determinant of $A$ and denoted by det $A$. Just as in the $2 \times 2$ case, it turns out that $A$ is invertible if and only if $\delta \neq 0$. (We prove this in Section 4.2.) As commented above, using formulas to compute matrix inverses is usually very inefficient. However, the fact that a matrix is invertible if and only if the determinant is nonzero is one of the most important facts in linear algebra. In particular, it becomes important when we study eigenvalues in Chapter 5.

Our first goal is to describe how to compute determinants for matrices larger than $2 \times 2$. The determinant of a $3 \times 3$ matrix is computable in terms of determinants of $2 \times 2$ matrices. Specifically, we define

$$egin{vmatrix} a_{11} & a_{12} & a_{13} \ a_{21} & a_{22} & a_{23} \ a_{31} & a_{32} & a_{33} \end{vmatrix} = a_{11} \begin{vmatrix} a_{22} & a_{23} \ a_{32} & a_{33} \end{vmatrix} - a_{12} \begin{vmatrix} a_{21} & a_{23} \ a_{31} & a_{33} \end{vmatrix} + a_{13} \begin{vmatrix} a_{21} & a_{22} \ a_{31} & a_{32} \end{vmatrix} \quad (4.2)$$

(Note the use of the vertical lines to denote determinants.)

Notice that in this formula the first $2 \times 2$ matrix on the right is what we get if we eliminate the row and column containing $a_{11}$ from the original $3 \times 3$ matrix:

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \ a_{21} & a_{22} & a_{23} \ a_{31} & a_{32} & a_{33} \end{bmatrix} = \begin{bmatrix} a_{22} & a_{23} \ a_{32} & a_{33} \end{bmatrix}$$

In formula (4.2), the determinant of this matrix is multiplied by $a_{11}$. Similarly, the term that is multiplied by $a_{12}$ is the determinant of the $2 \times 2$ matrix obtained by eliminating the row and column containing $a_{12}$, and the term that is multiplied by $a_{13}$ is the determinant of the $2 \times 2$ matrix obtained by eliminating the row and column containing $a_{13}$. We add the first product, subtract the second, and add the third.

# EXAMPLE 4.1

Compute det A, where

$$A = \begin{bmatrix} 2 & 0 & 1 \ 6 & 1 & 7 \ 4 & 5 & 9 \end{bmatrix}$$