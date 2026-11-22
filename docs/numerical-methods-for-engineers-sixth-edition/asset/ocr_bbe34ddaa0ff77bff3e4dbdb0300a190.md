$$ A_3 = \begin{vmatrix} 0.5 & 1 \\ 0.1 & 0.3 \end{vmatrix} = 0.5(0.3) - 1(0.1) = 0.05 $$

These can be used to evaluate the determinant, as in [Eq. (9.4)]

$$ D = 0.3(-0.07) - 0.52(0.06) + 1(0.05) = -0.0022 $$

Applying Eq. (9.5), the solution is

$$ x_1 = \frac{\begin{vmatrix} -0.01 & 0.52 & 1 \\ 0.67 & 1 & 1.9 \\ -0.44 & 0.3 & 0.5 \end{vmatrix}}{-0.0022} = \frac{0.03278}{-0.0022} = -14.9 $$

$$ x_2 = \frac{\begin{vmatrix} 0.3 & -0.01 & 1 \\ 0.5 & 0.67 & 1.9 \\ 0.1 & -0.044 & 0.5 \end{vmatrix}}{-0.0022} = \frac{0.0649}{-0.0022} = -29.5 $$

$$ x_3 = \frac{\begin{vmatrix} 0.3 & 0.52 & -0.01 \\ 0.5 & 1 & 0.67 \\ 0.1 & 0.3 & -0.44 \end{vmatrix}}{-0.0022} = \frac{-0.04356}{-0.0022} = 19.8 $$

For more than three equations, Cramer's rule becomes impractical because, as the number of equations increases, the determinants are time consuming to evaluate by hand (or by computer). Consequently, more efficient alternatives are used. Some of these alternatives are based on the last noncomputer solution technique covered in the next section—the elimination of unknowns.

# ## 9.1.3 The Elimination of Unknowns

The elimination of unknowns by combining equations is an algebraic approach that can be illustrated for a set of two equations:

$$ a_{11}x_1 + a_{12}x_2 = b_1 \quad (9.6) $$

$$ a_{21}x_1 + a_{22}x_2 = b_2 \quad (9.7) $$

The basic strategy is to multiply the equations by constants so that one of the unknowns will be eliminated when the two equations are combined. The result is a single equation that can be solved for the remaining unknown. This value can then be substituted into either of the original equations to compute the other variable.

For example, Eq. (9.6) might be multiplied by $a_{21}$ and Eq. (9.7) by $a_{11}$ to give

$$ a_{21}a_{11}x_1 + a_{12}a_{21}x_2 = b_1a_{21} \quad (9.8) $$

$$ a_{21}a_{11}x_1 + a_{22}a_{11}x_2 = b_2a_{11} \quad (9.9) $$