(c) It turns out that \( C = \frac{1}{9}A \) where \( A \) is as in Exercise 6.138. Let

\( Q_2 = \begin{bmatrix} 1 & 0 \ 0 & Q \end{bmatrix} \)

where \( Q \) is as in Exercise 6.138.b. Prove that \( Q_2 B_1 Q_2' = B_2 \) where \( B_2 \) is an upper triangular Hessenberg matrix.

(d) Use the symmetry of \( A \) to prove that \( B_2 \) is a symmetric, band width 1 matrix.

# 6.8 HERMITIAN AND UNITARY MATRICES

In Section 5.3, we discussed matrices having complex entries. In this section we study such matrices more deeply. We use “Hermitian geometry,” which is named after the French mathematician Charles Hermite (1822–1901).

Recall that \( \mathbb{C}^n \) is the set of all \( n \times 1 \) matrices with complex entries. Hence, the general element of \( \mathbb{C}^n \) is

\( Z = [z_1, z_2, \dots, z_n]^t \) (6.101)

where

\( z_k = x_k + i y_k \)

with \( i = \sqrt{-1} \). The space \( \mathbb{C}^n \) is a complex vector space. (See page 303.)

In Section 5.3, we commented that \( \mathbb{C} \) may be identified with \( \mathbb{R}^2 \). Specifically, \( z = x + iy \) is identified with

\( z_r = \begin{bmatrix} x \ y \end{bmatrix} \)

If \( w \) is a complex number, then multiplication by \( w \) may be described using a \( 2 \times 2 \) matrix. Specifically, if \( w = u + iv \) and \( z = x + iy \), then

\(\begin{aligned} wz &= (u + iv)(x + iy) \ &= (ux - vy) + i(vx + uy) \end{aligned}\)

Hence

\(\begin{aligned} (wz)_r &= \begin{bmatrix} ux - vy \ vx + uy \end{bmatrix} = \begin{bmatrix} u & -v \ v & u \end{bmatrix} \begin{bmatrix} x \ y \end{bmatrix} \end{aligned}\) (6.102)