At the beginning of this chapter, we saw how this shortcoming could be circumvented if the coefficient matrix is banded. For nonbanded systems, there is usually no simple way to avoid large memory requirements when using elimination methods. Because all computers have a finite amount of memory, this inefficiency can place a constraint on the size of systems for which elimination methods are practical.

Although a general algorithm such as the one in Fig. 11.6 is prone to the same constraint, the structure of the Gauss-Seidel equations [Eq. (11.5)] permits concise programs to be developed for specific systems. Because only nonzero coefficients need be included in Eq. (11.5), large savings of computer memory are possible. Although this entails more up-front investment in software development, the long-term advantages are substantial when dealing with large systems for which many simulations are to be performed. Both lumped- and distributed-utility systems can result in large, sparse matrices for which the Gauss-Seidel method has utility.

# 11.3 LINEAR ALGEBRAIC EQUATIONS WITH SOFTWARE PACKAGES

Software packages have great capabilities for solving systems of linear algebraic equations. Before describing these tools, we should mention that the approaches described in Chap. 7 for solving nonlinear systems can be applied to linear systems. However, in this section, we will focus on the approaches that are expressly designed for linear equations.

# 11.3.1 Excel

There are two ways to solve linear algebraic equations with Excel: (1) using the Solver tool or (2) using matrix inversion and multiplication functions.

Recall that one way to determine the solution of linear algebraic equations is

```
{X} = [A]^{-1}{B} (11.12)
```

Excel has built-in functions for both matrix inversion and multiplication that can be used to implement this formula.

# EXAMPLE 11.4 Using Excel to Solve Linear Systems

Problem Statement. Recall that in Chap. 10 we introduced the Hilbert matrix. The following system is based on the Hilbert matrix. Note that it is scaled, as was done previously in Example 10.3, so that the maximum coefficient in each row is unity.

```
[ 1  1/2  1/3 ] {x1}   { 1.833333 }
[ 1  2/3  1/2 ] {x2} = { 2.166667 }
[ 1  3/4  3/5 ] {x3}   { 2.35     }
```

The solution to this system is {X}^T = [ 1 1 1 ]. Use Excel to obtain this solution.

Solution. The spreadsheet to solve this problem is displayed in Fig. 11.17. First, the matrix [A] and the right-hand-side constants {B} are entered into the spreadsheet cells. Then, a set of cells of the proper dimensions (in our example 3 x 3) is highlighted by either clicking and dragging the mouse or by using the arrow keys while depressing the shift key. As in Fig. 11.7, we highlight the range: B5: D7.