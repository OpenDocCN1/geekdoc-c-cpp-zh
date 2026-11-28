# CRAMER'S RULE FOR SOLVING A 3 x 3 LINEAR SYSTEM

The unique solution to the linear system

\begin{cases} a_1x + b_1y + c_1z = k_1 \\ a_2x + b_2y + c_2z = k_2 \\ a_3x + b_3y + c_3z = k_3 \end{cases}

is

x = \frac{D_x}{D}, y = \frac{D_y}{D} \text{ and } z = \frac{D_z}{D}

where

D_x = \begin{vmatrix} k_1 & b_1 & c_1 \\ k_2 & b_2 & c_2 \\ k_3 & b_3 & c_3 \end{vmatrix}, D_y = \begin{vmatrix} a_1 & k_1 & c_1 \\ a_2 & k_2 & c_2 \\ a_3 & k_3 & c_3 \end{vmatrix}, D_z = \begin{vmatrix} a_1 & b_1 & k_1 \\ a_2 & b_2 & k_2 \\ a_3 & b_3 & k_3 \end{vmatrix}

and provided that

D = \begin{vmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{vmatrix} \neq 0

If D = 0, the equations are either inconsistent or dependent.

# NOTE

+   - If the determinant of the denominator, D, is not zero, there is a unique solution to the system of equations.
+   - If all determinants are zero, the system is dependent, that is, there is an infinite number of solutions.
+   - If the determinant of the denominator, D, is zero, and any of the determinants in the numerator is not zero, the system is inconsistent; that is, there is no solution.

# EXAMPLE 6.38

Use Cramer's rule to solve the system of linear equations:

\begin{cases} 3x - 2y - z = 2 \\ -x + 3y + z = 10 \\ 2x + 3y - 2z = -14 \end{cases}

SOLUTION For this example, we have

D = \begin{vmatrix} 3 & -2 & -1 \\ -1 & -3 & 1 \\ 2 & 3 & -2 \end{vmatrix} = 6