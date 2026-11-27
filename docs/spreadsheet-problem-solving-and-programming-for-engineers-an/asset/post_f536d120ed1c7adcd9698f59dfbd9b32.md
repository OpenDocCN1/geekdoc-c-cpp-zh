
A = [ a11 a12 ; a21 a22 ] |A| = a11a22 - a12a21

|B| = | b11 b12 b13 ; b21 b22 b23 ; b31 b32 b33 | = | b11 b21 b31 ; b12 b22 b32 ; b13 b23 b33 | - | b12 b13 ; b22 b23 ; b32 b33 | + | b13 b11 ; b23 b21 ; b33 b31 |
= b11( b22 b33 - b23 b32 ) - b12( b12 b33 - b13 b32 ) + b13( b12 b23 - b13 b22 )

3x3 reduces to evaluation of three 2x2 minors; this extends upwards to 4x4, reducing to four 3x3 minors, and so on

### FIGURE 7.21 Scheme for the determinant of a square matrix.

| | A | | | A | |
|---|---|---|---|---|---|
| 7 | A | -2516 | 7 | A | =MDETERM(A) |
| 12 | |B| | 6.66134E-16 | 12 | |B| | =MDETERM(B) |
| 12 | F | G | 12 | F | G |

### FIGURE 7.22 Application of the MDETERM function to compute determinants.

Excel provides an MDETERM function to find the determinant of a square matrix. It is based on a more efficient algorithm than the formulas depicted in Figure 7.21. Using the matrices from Figure 7.20, the results of the MDETERM function are shown in Figure 7.22. If we use the scheme in Figure 7.21, the second determinant in Figure 7.22 turns out to be identically zero. Excel's numerical method for the determinant returns a tiny number close to zero.

We can generalize our interpretation of the determinant and the MDETERM function. As the determinant of a square matrix approaches small values and eventually zero, it becomes ill-conditioned. This will lead to problems when, for example, we attempt to solve sets of linear equations where the matrix of coefficients yields inaccurate results related to roundoff error. Solving such sets is the topic of the next section.

## 7.3 SOLVING SETS OF LINEAR ALGEBRAIC EQUATIONS

Linear algebraic equations occur frequently in engineering and scientific problem solving. There are many numerical methods available for the solution of sets of these equations. Implementation of these with Excel requires coding in VBA. In this section, we will introduce a direct way for linear solution of sets of linear algebraic equations utilizing the built-in matrix functions introduced in Section 7.2. Figure 7.23 presents a specific example of three linear equations in three unknowns and a transformation that converts the system into vector-matrix format, finally with the general description Ax = b. This latter general form can be applied to sets of tens, hundreds, or even thousands of linear equations.

![img/b30cee89e6bb5e1b38816376a8ca7aa5_212_0.png]

### FIGURE 7.23 Example set of linear equations with vector-matrix description.

Through matrix math manipulations and utilizing Equation 7.9, we can solve the general description equation for x:

(A⁻¹A)x = A⁻¹b ⇒ Ix = A⁻¹b ⇒ x = A⁻¹b (7.10)

Computing the inverse of A and multiplying that with b is not the most efficient or accurate numeric technique for the solution of x, but it is convenient and adequately efficient in Excel because we have at hand the MINVERSE and MMULT functions. Figure 7.24 illustrates the use of these functions on the spreadsheet to solve the equations from Figure 7.23. This is a live solution, so any changes to the A matrix or b vector will affect the solution automatically.

The scheme shown in Figure 7.24 can be collapsed into a single formula for x by imbedding the MINVERSE function into the MMULT function. This is illustrated in Figure 7.25.

It is possible to have a set of linear equations that has no viable solution. This is caused by the fact that each equation is not unique. Rather, it can be formed from another equation or a combination of the other equations. This is revealed by

![img/b30cee89e6bb5e1b38816376a8ca7aa5_212_1.png]

### FIGURE 7.24 Employing the MINVERSE and MMULT functions to solve the example equations.

![img/b30cee89e6bb5e1b38816376a8ca7aa5_212_2.png]

### FIGURE 7.25 Solution of the set of equations with a single formula.

the A matrix being singular with its determinant being zero. With the numerical methods and precision of Excel, as we saw in the previous section, the determinant may not be identically zero but very small. One way to check the validity of a set of linear equations is to compute the determinant of the A matrix.⁴ One could approach the solution of a set of linear equations using the Solver. In this way, one would propose estimates for the unknowns, compute the left side of those equations, subtract that from the right-side constant, and sum the squares of those remainders. The Solver would then adjust the estimates to minimize the sum of squares. Given the ability to create a live solution with the MINVERSE and MMULT functions, there is little incentive to use the Solver in this way. However, when we approach the solution of sets of nonlinear equations, using the Solver is a valid approach.

## 7.4 SOLVING SETS OF NONLINEAR ALGEBRAIC EQUATIONS

If they are well-conditioned, as indicated by the determinant of their A matrix having a reasonable value, very large sets of linear equations can be readily solved. That is not the case for sets of nonlinear algebraic equations. These may have more than one solution or no solution. They may have a solution that is difficult to find. And, as the number of nonlinear equations increases beyond just a few, solution may be challenging or even impossible. We will investigate these issues with the following example set of two nonlinear equations.

- f₁(x₁,x₂) = x₁² - x₂ + 1 = 0
- f₂(x₁,x₂) = 2cos(x₁) - x₂ = 0
- (7.11)

Since we have just two equations, we can explore their solution graphically. This is a luxury we do not have with larger sets of equations. We do this by solving each equation analytically for x₂.

- x₂ = x₁² + 1
- x₂ = 2cos(x₁)
- (7.12)

and then graphing the lines of the two equations. Intersections of the lines indicate solutions. Figure 7.26 presents an Excel plot for the domain -2 ≤ x₁ ≤ 2 and captures the two possible solutions for these equations.

If we want to find the solution for the domain x₁ ≥ 0, our initial estimates should be in the neighborhood of the solution on the right of Figure 7.26. As an example, we might choose x₁ = 1, x₂ = 3. Figure 7.27 shows the setup on a spreadsheet to attempt a solution with the Solver. Initial estimates for x₁ and x₂ are provided in two cells, named x_1 and x_2. These are used to evaluate the left sides of the Equations 7.11 in cells named f_1 and f_2. The goal is that these values should approach zero so that the equations are satisfied. To provide a single criterion for the Solver, the SUMSQ function is used to provide the sum of squares of f_1 and f_2.

![img/b30cee89e6bb5e1b38816376a8ca7aa5_214_0.png]

### FIGURE 7.26 Plot of curves for two nonlinear equations showing solutions at their intersections.

![img/b30cee89e6bb5e1b38816376a8ca7aa5_214_1.png]

### FIGURE 7.27 Setup of two nonlinear equations for solution using the Solver.

The Solver can then be invoked to minimize the value in the SSE cell by adjusting the x_1 and x_2 cell values. This is shown in Figure 7.28. With the SSE at approximately 10^-12, it is clear that a close approximation to the solution has been determined in the x_1 and x_2 cells. With reference to Figure 7.26, we see that this is the intersection of the curves on the right, in the positive x direction.

![img/b30cee89e6bb5e1b38816376a8ca7aa5_214_2.png]

### FIGURE 7.28 Utilizing the Solver to determine the solution of the two nonlinear equations.

An initial estimate closer to the solution on the left in Figure 7.26 would then converge to that location. Again, because we have only two equations, we can corroborate our results graphically. You will explore the solution of more than two simultaneous equations in the last problem at the end of this chapter. You will note that the use of the Solver is a manual operation, thus not a live solution. It is possible to set up a live solution, and we will address that in Section 7.6.

## 7.5 SOLVING DIFFERENTIAL EQUATIONS

Most differential equations that arise in science and engineering do not have analytical solutions and must be solved numerically; that is, with computers. These can be single equations or sets of equations that describe rates of change with respect to an independent variable like time or position.

With reference to single equations, there are two types that lead to different numerical methods for their approximate solution. The first types equations where the rate of change of the dependent variable, dy/dt, is solely a function of the independent variable, t.

```
\frac{dy}{dt} = f_1(t) \quad \text{where } y(t=0) = y_0 \quad (7.13)
```

The second type, which is more complex, deals with differential equations where the rate of change depends on both the dependent and the independent variables.

```
\frac{dy}{dt} = f_2(t, y) \quad \text{where } y(t=0) = y_0 \quad (7.14)
```

We distinguish between these types as their solution strategies can differ. The solution to the first type can be written as

```
\int_{y_0}^{y(t)} dy = y(t) - y_0 = \int_{0}^{t} f_1(t) dt \quad (7.15)
```

and the technique applied is to evaluate the integral on the right by “area under the curve” or quadrature methods. The solution to the second type requires numerical methods that approximate y step by step in time. We will illustrate both solution types in this section.

As an aside, we will mention two variations on the above classification. The first is an equation of the form

```
\frac{dy}{dt} = y - f(t) \quad y(0) = y_0 \quad (7.16)
```
