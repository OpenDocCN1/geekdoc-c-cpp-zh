The general solution to $y' = ay$ is $y = Ce^{at}$, where $C$ is an arbitrary constant. Hence,

$$\begin{bmatrix} z_1 \\ z_2 \end{bmatrix} = \begin{bmatrix} C_1 e^{2t} \\ C_2 e^{4t} \end{bmatrix}$$

where $C_1$ and $C_2$ are arbitrary constants. Since $Z = Q^{-1}X, QZ = X$, implying

$$X = \begin{bmatrix} -1 & -1 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} C_1 e^{2t} \\ C_2 e^{4t} \end{bmatrix}$$

Hence,

$$x = -C_1 e^{2t} + C_2 e^{4t} \\ y = C_1 e^{2t} + C_2 e^{4t}$$ (5.15)

In general, if $X = [x_1, x_2, ..., x_n]'$ is a vector of functions, we define $X' = [x'_1, x'_2, ..., x'_n]'$. If $A$ is an $n \times n$ matrix, then the equation

$$X' = AX$$ (5.16)

is said to be a first-order **system of linear differential equations**. Solving the system means finding functions $x_1, x_2, ..., x_n$ that make it valid. If $A$ is diagonalizable, then the system may always be solved just as in Example 5.7. Specifically, we write $A = QDQ^{-1}$, where $D$ is diagonal. As in Example 5.7, we set $Z = Q^{-1}X$, in which case our system becomes

$$Z' = DZ$$

Then $z'_i = \lambda_i z_i$, where $\lambda_i$ is the $i$th diagonal entry of $D$, implying that

$$Z = [C_1 e^{\lambda_1 t}, C_2 e^{\lambda_2 t}, ..., C_n e^{\lambda_n t}]$$ (5.17)

where $C_i$ are arbitrary constants. Our solution is then computed from $X = QZ$.

# EXAMPLE 5.8

Find functions $x_1, x_2$, and $x_3$ in $C^\infty(\mathbb{R})$ such that

$$x'_1 = 3x_1 + x_2 \\ x'_2 = x_2 \\ x'_3 = 4x_1 + 2x_2 + x_3$$ (5.18)

Solution. Equation (5.18) is equivalent to

$$X' = AX$$