We see that $z$ is arbitrary. In particular, $z$ may be chosen to be nonzero, showing that $C$ is linearly dependent on $A$ and $B$. In fact, if we choose some specific value for $z$, say, $z = 1$, we find $y = \frac{1}{3}$ and $x = -\frac{1}{3}$. Formula (2.2) then says that

\[-\frac{A}{3} + \frac{B}{3} + C = \mathbf{0}\]

Hence, $C = A/3 - B/3$. This is easily seen to be equivalent to the relation observed above.

# EXAMPLE 2.3

Test the set formed by the following matrices for linear dependence. If linear dependence is found, use your results to express one as a linear combination of the others.

\(\begin{bmatrix} 1 & 2 \\ 1 & 3 \end{bmatrix}, \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}, \begin{bmatrix} -1 & -2 \\ -3 & -5 \end{bmatrix}, \begin{bmatrix} -1 & -2 \\ 0 & -2 \end{bmatrix}\)

Solution. Let us denote these matrices by $A, B, C,$ and $D$, respectively. Consider the equation

\(xA + yB + zC + wD = \mathbf{0} \quad (2.3)\)

Substituting for $A, B, C,$ and $D$ and combining, we have

\(x \begin{bmatrix} 1 & 2 \\ 1 & 3 \end{bmatrix} + y \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} + z \begin{bmatrix} -1 & -2 \\ -3 & -5 \end{bmatrix} + w \begin{bmatrix} -1 & -2 \\ 0 & -2 \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}\)
\(\begin{bmatrix} x + y - z - w & 2x + 2y - 2z - 2w \\ x + 2y - 3z & 3x + 4y - 5z - 2w \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}\)

This yields the system

\(x + y - z - w = 0\)
\(2x + 2y - 2z - 2w = 0\)
\(x + 2y - 3z = 0\)
\(3x + 4y - 5z - 2w = 0\)

The reduced augmented matrix for this system is

\(\begin{bmatrix} 1 & 0 & 1 & -2 & 0 \\ 0 & 1 & -2 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix}\)