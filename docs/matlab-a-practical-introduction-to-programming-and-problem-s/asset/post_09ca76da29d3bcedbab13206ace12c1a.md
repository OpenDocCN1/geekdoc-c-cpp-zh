
```
>> [a eye(size(a))]
ans =
  1   3   7   1   0   0
  2   5   4   0   1   0
  9   8   6   0   0   1
```

Of course, as we have seen already, it is more efficient to preallocate the matrix to the correct dimensions to begin with. Particularly for large matrices, augmenting a matrix in this fashion is inefficient.

### 12.1.6 Vector operations

Since vectors are just special cases of matrices, the matrix operations previously described (addition, subtraction, scalar multiplication, multiplication, transpose) work on vectors as well, as long as the dimensions are correct.

For vectors, we have already seen that the transpose of a row vector is a column vector, and the transpose of a column vector is a row vector.

To multiply vectors, they must have the same number of elements, but one must be a row vector and the other a column vector. For example, for a column vector c and row vector r:

```
c = [5; 3; 7; 1]   r = [6 2 3 4]
```

Note that r is 1 x 4, and c is 4 x 1. Recall that to multiply two matrices,

```
[A]_{m x n} [B]_{n x p} = [C]_{m x p}
```

so

```
[r]_{1 x 4} [c]_{4 x 1} = [s]_{1 x 1}
```

or, in other words, a scalar:

```
[6 2 3 4] [5; 3; 7; 1] = 6 * 5 + 2 * 3 + 3 * 7 + 4 * 1 = 61
```

whereas [c]_{4 x 1} [r]_{1 x 4} = [M]_{4 x 4}, or in other words, a 4 x 4 matrix:

```
[5; 3; 7; 1] [6 2 3 4] = [30 10 15 20; 18 6 9 12; 42 14 21 28; 6 2 3 4]
```

In MATLAB, these operations are accomplished using the `*` operator, which is the matrix multiplication operator. First, the column vector `c` and row vector `r` are created.

```
>> c = [5 3 7 1]';
>> r = [6 2 3 4];
>> r * c
```

ans =
   61

```
>> c * r
```

ans =
   30   10   15   20
   18    6    9   12
   42   14   21   28
    6    2    3    4

### Dot product and cross product

There are also operations specific to vectors: the dot product and cross product. The dot product, or inner product, of two vectors a and b is written as a·b and is defined as

$a_1b_1 + a_2b_2 + a_3b_3 + ... + a_nb_n = \sum_{i=1}^n a_ib_i$

In other words, this is like matrix multiplication when multiplying a row vector a by a column vector b; the result is a scalar. This can be accomplished using the `*` operator and transposing the second vector, or by using the dot function in MATLAB:

```
>> vec1 = [4 2 5 1];
>> vec2 = [3 6 1 2];
>> vec1 * vec2'
```

ans =
   31

```
>> dot(vec1,vec2)
```

ans =
   31

The cross product or outer product a × b of two vectors a and b is defined only when both a and b are vectors in three-dimensional space, which means that both must have three elements. It can be defined as a matrix multiplication of a matrix composed from the elements from a in a particular manner shown here and the column vector b.

$a \times b = \begin{bmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{bmatrix} \begin{bmatrix} b_1 \\ b_2 \\ b_3 \end{bmatrix} = [a_2b_3 - a_3b_2, a_3b_1 - a_1b_3, a_1b_2 - a_2b_1]$

MATLAB has a built-in function cross to accomplish this.

```
>> vec1 = [4 2 5];
>> vec2 = [3 6 1];
>> cross(vec1,vec2)
ans =
-28  11  18
```

## 12.2 MATRIX SOLUTIONS TO SYSTEMS OF LINEAR ALGEBRAIC EQUATIONS

A linear algebraic equation is an equation of the form

a₁x₁ + a₂x₂ + a₃x₃ + ... + aₙxₙ = b

where the a's are constant coefficients, the x's are the unknowns, and b is a constant. A solution is a sequence of numbers that satisfy the equation. For example,

4x₁ + 5x₂ - 2x₃ = 16

is such an equation in which there are three unknowns: x₁, x₂, and x₃. One solution to this equation is x₁ = 3, x₂ = 4, and x₃ = 8, since 4 * 3 + 5 * 4 - 2 * 8 is equal to 16.

A system of linear algebraic equations is a set of equations of the form:

a₁₁x₁ + a₁₂x₂ + a₁₃x₃ + ... + a₁ₙxₙ = b₁
a₂₁x₁ + a₂₂x₂ + a₂₃x₃ + ... + a₂ₙxₙ = b₂
a₃₁x₁ + a₃₂x₂ + a₃₃x₃ + ... + a₃ₙxₙ = b₃
:
:
:
aₘ₁x₁ + aₘ₂x₂ + aₘ₃x₃ + ... + aₘₙxₙ = bₘ

This is called an m x n system of equations; there are m equations and n unknowns.

Because of the way that matrix multiplication works, these equations can be represented in matrix form as A x = b where A is a matrix of the coefficients, x is a column vector of the unknowns, and b is a column vector of the constants from the right side of the equations:

```
A [ a₁₁ a₁₂ a₁₃ ... a₁ₙ ]   [ x₁ ]   [ b₁ ]
  [ a₂₁ a₂₂ a₂₃ ... a₂ₙ ]   [ x₂ ]   [ b₂ ]
  [ a₃₁ a₃₂ a₃₃ ... a₃ₙ ]   [ x₃ ] = [ b₃ ]
  [ ...  ...  ... ... ... ]   [ ...]   [ ...]
  [ aₘ₁ aₘ₂ aₘ₃ ... aₘₙ ]   [ xₙ ]   [ bₘ ]
```

A solution set is the set of all possible solutions to the system of equations (all sets of values for the unknowns that solve the equations). All systems of linear equations have either of the following:

- no solutions
- one solution
- infinitely many solutions

One of the main concepts of the subject of *linear algebra* is the different methods of solving (or, attempting to!) systems of linear algebraic equations. MATLAB has many functions that assist in this process.

Once the system of equations has been written in matrix form, what we want is to solve the equation *Ax = b* for the unknowns *x*. To do this, we need to isolate *x* on one side of the equation. If we were working with scalars, we would need to divide both sides of the equation by *A*. In fact, with MATLAB we can use the **divided into** operator to do this. However, most languages cannot do this with matrices, so we instead multiply both sides of the equation by the inverse of the coefficient matrix *A*:

```
A⁻¹ A x = A⁻¹ b
```

Then, because multiplying a matrix by its inverse results in the identity matrix *I*, and because multiplying any matrix by *I* results in the original matrix, we have:

```
I x = A⁻¹b
```

or

```
x = A⁻¹b
```

This means that the column vector of unknowns *x* is found as the inverse of matrix *A* multiplied by the column vector *b*. So, if we can find the inverse of *A*, we can solve for the unknowns in *x*.

For example, consider the following equations with three unknowns— *x₁*, *x₂*, and *x₃*:

```
4x₁ - 2x₂ + 1x₃ = 7
1x₁ + 1x₂ + 5x₃ = 10
-2x₁ + 3x₂ - 1x₃ = 2
```

We write this in the form *Ax = b* where *A* is a matrix of the coefficients, *x* is a column vector of the unknowns *xₙ*, and *b* is a column vector of the values on the right side of the equations:

```
      A           x           b
[ 4  -2   1 ] [x₁]       [ 7 ]
[ 1   1   5 ] [x₂]  =   [10 ]
[-2   3  -1 ] [x₃]       [ 2 ]
```

The solution is then *x = A⁻¹b*. In MATLAB there are two simple ways to solve this. The built-in function *inv* can be used to get the inverse of *A* and then we multiply this by *b*, or we can use the divided into operator.

```
>> A = [4 -2 1; 1 1 5; -2 3 -1];
>> b = [7;10;2];
>> x = inv(A) * b
x =
   3.0244
   2.9512
   0.8049
>> x = A\b
x =
   3.0244
   2.9512
   0.8049
```

### 12.2.1 Solving 2 x 2 systems of equations

Although this may seem easy in MATLAB, in general, finding solutions to systems of equations is not. However, 2 x 2 systems are fairly straightforward, and there are several methods of solution for these systems for which MATLAB has built-in functions.

Consider the following 2 x 2 system of equations:

```
x1 + 2x2 = 2
2x1 + 2x2 = 6
```

First, to visualize the solution, we will change both equations to the equation of a straight line by writing each in the form y = mx + b (by changing x1 to x and x2 to y):

| x + 2y = 2 | -> 2y = -x + 2 | -> y = -0.5x + 1 |
| --- | --- | --- |
| 2x + 2y = 6 | -> 2y = -2x + 6 | -> y = -x + 3 |

In MATLAB we can plot these lines using a script; the results are seen in Figure 12.1.

```
% Plot a 2 by 2 system as straight lines
x = -2:5;
y1 = -0.5 * x + 1;
y2 = -x + 3;
plot(x,y1,x,y2)
axis([-2 5 -4 6])
xlabel('x')
ylabel('y')
title('Visualize 2 x 2 system')
```

The intersection of the lines is the point (4, -1). In other words, x = 4 and y = -1. Changing back to x1 and x2, we have x1 = 4 and x2 = -1. This allows us to visualize the solution.

![](img/bc8d48fdf2085fada03ec857f02d9145_392_0.png)

**FIGURE 12.1** Visualizing $2 \times 2$ systems of equations as straight lines

This system of equations in matrix form is:

$$ \begin{bmatrix} 1 & 2 \\ 2 & 2 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 2 \\ 6 \end{bmatrix} $$

We have already seen that the solution is $x = A^{-1} b$, so we can solve this if we can find the inverse of A. One method of finding the inverse for a $2 \times 2$ matrix involves calculating the *determinant* D.

For a $2 \times 2$ matrix

$$ A = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix} $$

the determinant D is defined as:

$$ D = \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix} = a_{11}a_{22} - a_{12}a_{21} $$

It is written using vertical lines around the coefficients of the matrix, and is defined as the product of the values on the diagonal minus the product of the other two numbers.

For a $2 \times 2$ matrix, the matrix inverse is defined in terms of D as

$$ A^{-1} = \frac{1}{D} \begin{bmatrix} a_{22} & -a_{12} \\ -a_{21} & a_{11} \end{bmatrix} $$

**Note**

If the determinant D is 0, it will not be possible to find the inverse of the matrix A.

The inverse is therefore the result of multiplying the scalar 1/D by every element in the previous matrix. Note that this is not the matrix A, but is determined using the elements from A in the following manner: the values on the diagonal are reversed, and the negation operator is used on the other two values.

For our coefficient matrix,

$$ A = \begin{bmatrix} 1 & 2 \\ 2 & 2 \end{bmatrix}, \quad D = \begin{vmatrix} 1 & 2 \\ 2 & 2 \end{vmatrix} = 1 * 2 - 2 * 2 \text{ or } -2 $$

so

$$ A^{-1} = \frac{1}{1 * 2 - 2 * 2} \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} = \frac{1}{-2} \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} = \begin{bmatrix} -1 & 1 \\ 1 & -1/2 \end{bmatrix} $$

and

$$ \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} -1 & 1 \\ 1 & -1/2 \end{bmatrix} \begin{bmatrix} 2 \\ 6 \end{bmatrix} $$
