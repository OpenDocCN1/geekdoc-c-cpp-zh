
## CHAPTER 18 REVIEW

### IMPORTANT TERMS AND CONCEPTS

- Feasible region
- Feasible solution
- Inequalities
- Linear
- Linear system
- Nonlinear
- Properties
- Linear programming
- Nonlinear system of equations
- Objective function
- Substitution method

### REVIEW EXERCISES

- In Exercises 1–8, solve each inequality both algebraically and graphically.
  - 1. 3x < -12
  - 2. 4x + 5 < 6
  - 3. 2x - 7 ≥ 15
  - 4. 7 - 5x < 2 + 3x
  - 5. (2x + 5)/4 < (4x - 1)/3
  - 6. |2x - 1| ≤ 5
  - 7. |3x + 2| > 7
  - 8. 2x + 3 < 13 ≤ 3x - 9

- In Exercises 9–13, solve each inequality graphically.
  - 9. -2x + y < 5
  - 10. 2x + 3y ≥ 6
  - 11. 4x - 3y < 3
  - 12. y > 2x^2 - 5
  - 13. y ≤ x^2 - 6x + 9

- In Exercises 14–21, graph each system of equations or inequalities.
  - 14. { x + y = 8; x^2 + y^2 = 49 }
  - 15. { x^2 + y^2 = 9; x^2 = 5y }
  - 16. { 2x^2 - y^2 = 8; x^2 + 2y^2 = 4 }
  - 17. { 2x + 4y^2 = 16; xy = 10 }
  - 18. { x + 3y < 5; x - 4y ≤ 8 }
  - 19. { 4x - y ≤ 4; y + x > -2; y - x < 1 }
  - 20. { 2x + y - 3 < 0; x - 2y - 4 ≥ 0 }
  - 21. { 3x - y ≤ -2; 4 - x - y ≥ 0; x > -3; 2x + y > -4 }

- In Exercises 22–23, find the maximum or minimum value (as specified) of the objective function that is subject to the given constraints.
  - 22. Maximum P = 3x + 5y and { x + y ≤ 5; y - x ≥ -2; x ≥ -1; x ≤ 3 }
  - 23. Minimum F = 4x - 3y and { 2x + y ≤ 6; y ≥ x/2 - 3; x ≥ -1; y ≤ 4x - 1 }

- Solve Exercises 24–27.
  - 24. The length of a computer chip is given as 7.0 mm < l < 7.5 mm and the width as 1.4 mm < w < 1.6 mm. What is the range of the area?
  - 25. Electronics Two resistances R1 and R2 connected in parallel must have a total resistance R of at least 4 Ω. If R1R2 = 20 Ω, what are acceptable values for R1 + R2? Remember R = R1R2/(R1 + R2).
  - 26. **Transportation** A trucker was delayed 30 min because of trouble loading the shipment. To make up for the delay, the trucker increased the speed and took advantage of interstate highways. The speed was increased by an average of 4 mph, and as a result, the trucker was on time, 7 h and 30 min after leaving. Find the usual average speed of the trucker and the distance the truck traveled.
  - 27. **Business** A robotics manufacturing company makes two types of robots: a cylindrical coordinate robot (Model C) and a spherical (polar coordinate) robot (Model S). Each robot has two assembly stations. The number of hours needed at each station and the profit of each robot are given in the following table.

| Robot | Station 1 (hours) | Station 2 (hours) | Profit ($) |
|---|---|---|---|
| C | 12 | 15 | 1,250 |
| S | 18 | 10 | 1,620 |

During the next month, the workers will take their vacations. As a result, the company will only have enough workers for 220 h at Station 1 and 180 h at Station 2. How many of each robot should be manufactured in order to make the most profit?

## CHAPTER 18 TEST

- 1. Solve the inequality \( 5x > 30 \), both algebraically and graphically.
- 2. Solve \( |4x + 5| < 17 \), both algebraically and graphically.
- 3. Solve \( \frac{4x - 5}{2} \le \frac{7x - 2}{3} \), both algebraically and graphically.
- 4. Solve \( (x - 2)(x - 5) > 0 \), both algebraically and graphically.
- 5. Solve \( 5x^2 + 3x \le 2x^2 - x - 1 \), both algebraically and graphically.
- 6. Graph this system of inequalities:
  { x + 2y > 4
    3x - y ≤ 3 }
- 7. A brand-X multivitamin tablet contains 12 mg of iron and 10 mg of zinc. Each brand-Y tablet contains 5 mg of iron and 8 mg of zinc. A nutritionist suggests that a patient take at least 80 mg of iron and 90 mg of zinc each day. The brand-X tablets cost 4 cents each and brand-Y pills are 6 cents each.
  - (a) How many of each pill should the patient take each day to satisfy the nutritionist's suggestion at the minimum cost?
  - (b) What is the minimum cost?

## 19 MATRICES

![](img/dc317dd5d49b1e251f8b6236a66beb18_926_0.png)

Kirchhoff's laws can be used to write a system of linear equations. In Section 19.4, we will learn how to use matrices to solve this linear system and determine the currents in each electric circuit's path.

In Chapter 6, we studied systems of equations and we learned that determinants can be used to help solve systems of linear equations. In this chapter, another technique for solving systems of equations will be introduced. This technique uses matrices. The introduction of computers has led to increased applications of matrices in engineering, physics, biology, information science, transportation, and other technical areas. We will use calculators to help us work with matrices.

## OBJECTIVES

### AFTER COMPLETING THIS CHAPTER, YOU WILL BE ABLE TO:

- Identify various types of arrays, vectors, and matrices, and recognize their dimensions.
- Write the transpose of a matrix.
- Add, subtract, and multiply matrices.
- Use technology to perform operations on matrices.
- Employ matrix operations to solve applications.
- Use technology to find the inverse of a nonsingular matrix.

## 19.1 MATRICES

### DIMENSION

A matrix is a rectangular array of numbers arranged in rows and columns. A matrix with m rows and n columns is an m × n matrix. (m × n is read m by n.) The dimensions of a matrix are given in the form m × n, where m represents the number of rows and n the number of columns.

A matrix is often used for presenting numerical data in a condensed form.

[4 3 7; 8 19 -11] is a matrix with dimension 2 × 3.

[5 8 -9 12; 4 0 -3 5.7; 9 3 21 -6] is a 3 × 4 matrix.

[2 4 6 8 9] is a 1 × 5 matrix.

[10; 8; 7; 6; 3] is a 5 × 1 matrix.

Suppose a company makes two types of robots, C and S. Model C requires 78 h to assemble and contains 14 Type I computer chips, 7 Type II chips, and 16 m of wiring. Model S requires 65 h to assemble and contains 12 Type I chips, 9 Type II chips, and 11 m of wiring. The company makes a profit of $1,250 on each Model C it sells and $1,500 on each Model S. This information can be presented in a rectangular array or matrix like the following.

| | Hours | Type I chip | Type II chip | Wiring (m) | Profit ($) |
|---|---|---|---|---|---|
| Model C | 78 | 14 | 7 | 16 | 1,250 |
| Model S | 65 | 12 | 9 | 11 | 1,500 |

The numbers in the first row indicate the data for the Model C robot and those in the second row indicate the Model S data. This is a simple example of a matrix that has two rows and five columns.

### ROW AND COLUMN VECTORS

A matrix of dimension 1 × n is a row vector and a matrix of dimension m × 1 is a column vector.

Some row vectors are:
[2 4 6] [4 6 0 -7 0] [1 -3 2 8] [9]

Some column vectors are:
[ 2 ] [ 1 ] [ 4 ] [9]
[ 4 ] [-3 ] [ 6 ]
[ 6 ] [ 2 ] [ 0 ]
      [ 8 ] [-7 ]
            [ 0 ]

Notice that [9] is both a row vector and a column vector.

### ZERO MATRIX

A matrix is a zero matrix if all the elements are zero. The matrix

| 0 | 0 |
|---|---|
| 0 | 0 |
| 0 | 0 |

is a zero matrix of dimension 3 × 2.

### SQUARE MATRIX

A matrix with the same number, n, of rows and columns is a square matrix of order n.

### EXAMPLE 19.3

The matrix
[ 2 1 ]
[ 5 7 ]
is a square matrix of order 2 and the matrix
[ 5 -7 8 ]
[ 2 -1 0 ]
[ 0 3 5 ]
is a square matrix of order 3.

A double-subscript notation has been developed to allow us to refer to specific elements. The first numeral in the subscripts refers to the row in which the element lies and the second numeral refers to the column. An example of this notation is matrix A.

```
A = [ a11 a12 a13 a14 ]
    [ a21 a22 a23 a24 ]
    [ a31 a32 a33 a34 ]
    [ a41 a42 a43 a44 ]
```

The elements a11, a22, a33, a44 are the main diagonal of this square matrix of order 4.

### COEFFICIENT MATRIX

When working with a system of linear equations, a coefficient matrix can be formed from the coefficients of the equations. For example, the system

```
{ 2x + 3y - 5z = 8
  4x - 7y + 22z = 15 }
```

has the coefficient matrix

```
[ 2  3 -5 ]
[ 4 -7 22 ]
```

### AUGMENTED MATRIX

If the column vector formed by the constants to the right of the equal symbols, [ 8 ]
[ 15 ], is adjoined to the right of the coefficient matrix, we get a new matrix called the augmented matrix of the system of linear equations. For example, for the system used previously,

```
{ 2x + 3y - 5z = 8
  4x - 7y + 22z = 15 }
```
