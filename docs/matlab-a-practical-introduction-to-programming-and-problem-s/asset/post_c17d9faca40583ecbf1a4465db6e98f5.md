
![](img/bc8d48fdf2085fada03ec857f02d9145_374_0.png)

FIGURE 11.37 Patch with red edge

![](img/bc8d48fdf2085fada03ec857f02d9145_374_1.png)

FIGURE 11.38 Hockey rink

- 35. A hockey rink looks like a rectangle with curvature. Draw a hockey rink, as in Figure 11.38.
- 36. Use the cylinder function to create x, y, and z matrices and pass them to the surf function to get a surface plot. Experiment with different arguments to cylinder.
- 37. Get into the Help, and learn how to do a contour plot.

## Matrix Representation of Linear Algebraic Equations

- linear algebraic equation
- symbolic mathematics
- matrix equality
- square matrix
- main diagonal
- diagonal matrix
- trace
- identity matrix
- banded matrix
- tridiagonal matrix
- lower triangular matrix
- upper triangular matrix
- symmetric matrix
- array operations
- matrix addition
- matrix subtraction
- scalar multiplication
- array multiplication
- matrix multiplication
- inner dimensions
- outer dimensions
- matrix inverse
- matrix augmentation
- dot product
- cross product or outer product
- coefficients
- unknowns
- solution set
- method of substitution
- determinant
- Gauss elimination
- Gauss-Jordan
- elimination
- elementary row operations
- forward elimination
- back substitution
- reduced row echelon form
- skew symmetric

- 12.1 Matrix Definitions ............ 368
- 12.2 Matrix Solutions to Systems of Linear Algebraic Equations ............ 381

A linear algebraic equation is an equation of the form

```
a₁x₁ + a₂x₂ + a₃x₃ + ... + aₙxₙ = b
```

Solutions to sets of equations in this form are important in many applications. In the MATLAB® product, to solve systems of equations, there are basically two methods:

- Using a matrix representation
- Using the solve function (which is part of Symbolic Math Toolbox™)

In this chapter, we first investigate matrix and vector operations and then use these to solve linear algebraic equations. The use of *symbolic mathematics* including the solve function will be covered in Chapter 15.

## 12.1 MATRIX DEFINITIONS

As we have already seen, a *matrix* can be thought of as a table of values in which there are both rows and columns. The general form of a matrix A (which is sometimes written as [A]) is shown here:

```
A = [ d11 d12 ... d1n
      d21 d22 ... d2n
      .   .       .
      .   .       .
      .   .       .
      dm1 dm2 ... dmn ] = aij i = 1, ..., m; j = 1, ..., n
```

This matrix has m rows and n columns, so the size is m x n.

A vector is a special case of a matrix, in which one of the dimensions (either m or n) is 1. A *row vector* is a 1 x n matrix. A *column vector* is an m x 1 matrix. A *scalar* is a special case of a matrix in which both m and n are 1, so it is a single value or a 1 x 1 matrix.

### 12.1.1 Matrix properties

In this section we will define some special properties of matrices.

Two matrices are said to be *equal* to each other only if all corresponding elements are equal to each other. For this to be true, their sizes must be the same as well. The definition is [A] = [B] if aij = bij for all i, j.

### THE PROGRAMMING CONCEPT

To test to see whether two matrices are equal to each other or not, both matrices are passed to a function that will return 1 for logical true if they are the same or 0 for logical false if not or if they are not the same size. To write our own function, a flag is first set to 1, for *logical true*. If the two matrices are not the same size, the flag is set to 0 for *false*. Otherwise, using a nested *for* loop, each element in the first matrix argument *mata* is compared to the corresponding element in *matb*; if they are not the same, the flag is set to 0 for *false*.

```
mysequal.m
function mflag = mysequal(mata,matb)
% mysequal receives two matrices and returns
% logical 1 if they are equal or 0 if not
% Format: mysequal(matrix1, matrix2)

% Assume true until & unless found to be false
myflag = logical(1);
[r c] = size(mata);
if all(size(mata) ~= size(matb))
    myflag = logical(0);
else
    for i=1:r
        for j=1:c
            if mata(i,j) ~= matb(i,j)
                myflag = logical(0);
            end
        end
    end
end
end

>> mata = [2 5 8; 1 3];
>> matb = [2 3 8; 1 2 3];
>> myisequal(mata,matb)
ans =
  1
```

### THE EFFICIENT METHOD

In MATLAB, as we have seen, the isequal function will also accomplish this:

```
>> isequal(mata,matb)
ans =
  1
```

In addition, the isequal function will return logical 0 for false if the two matrices are not the same size.

### 12.1.2 Square matrices

If a matrix has the same number of rows and columns (e.g., if m == n), the matrix is square. The definitions that follow in this section only apply to square matrices.

The main diagonal of a square matrix is the set of terms a_ii for which the row and column indices are the same, so from the upper left element to the lower right. For example, for the following matrix the set of numbers is 1, 6, 11, and 16.

```
[ 1  2  3  4 ]
[ 5  6  7  8 ]
[ 9 10 11 12 ]
[13 14 15 16 ]
```

This is sometimes called just the *diagonal*.

A square matrix is a *diagonal matrix* if all values that are not on the diagonal are 0. The numbers on the diagonal, however, do not have to be all nonzero, although frequently they are. Mathematically, this is written as $a_{i,j} = 0$ for $i \neq j$. The following is an example of a diagonal matrix:

```
[ 4  0  0 ]
[ 0  9  0 ]
[ 0  0  5 ]
```

MATLAB has a function `diag` that will return the diagonal of a matrix as a column vector; transposing will result in a row vector instead.

```
>> mymat = reshape(1:16,4,4)'
mymat =
   1   2   3   4
   5   6   7   8
   9  10 11 12
  13 14 15 16

>> diag(mymat)'
ans =
   1   6  11  16
```

The `diag` function can also be used to take a vector of length $n$ and create an $n \times n$ square diagonal matrix with the values from the vector on the diagonal:

```
>> v = 1:4;
>> diag(v)
ans =
   1   0   0   0
   0   2   0   0
   0   0   3   0
   0   0   0   4
```

So, the `diag` function can be used two ways: (1) pass a matrix and it returns a vector; or (2) pass a vector and it returns a matrix!

### PRACTICE 12.1

Write a function called `isdiagonal` that will return logical 1 for true if a square matrix is a diagonal matrix, or logical 0 for false if not.

The **trace** of a square matrix is the sum of all the elements on the diagonal. For example, for the diagonal matrix created using *v*, it is 1 + 2 + 3 + 4, or 10.

### QUICK QUESTION!

How could we calculate the trace of a square matrix? Answer: See the following Programming Concept and Efficient Method.

### THE PROGRAMMING CONCEPT

To calculate the trace of a square matrix, only one loop is necessary since the only elements in the matrix we are referring to have subscripts (i, i). So, once the size has been determined, the loop variable can iterate from 1 through the number of rows from 1 through the number of columns (it doesn't matter which, since they have the same value). The following function calculates and returns the trace of a square matrix, or an empty vector if the matrix argument is not square.

```
mytrace.m
function outsum = mytrace(mymat)
% mytrace calculates the trace of a square matrix
% or an empty vector if the matrix is not square
% Format: mytrace (matrix)

[r c] = size (mymat);
if r == c
    outsum = [];
else
    outsum = 0;
    for i = 1:r
        outsum = outsum + mymat (i,i);
    end
end
end

>> mymat = reshape(1:16,4,4)'
mymat =
 1  2  3  4
 5  6  7  8
 9 10 11 12
13 14 15 16

>> mytrace(mymat)
ans =
 34
```

### THE EFFICIENT METHOD

In MATLAB, there is a built-in function trace to calculate the trace of a square matrix:

```
>> trace(mymat)
ans =
34
```

> **Note**
> i is built into MATLAB as the square root of -1, so another name is used for the function that creates an identity matrix: eye, which sounds like "i" (... get it?).

A square matrix is an **identity** matrix, called [I], if a_ij = 1 for i == j and a_ij = 0 for i ~= j. In other words, all of the numbers on the diagonal are 1 and all others are 0. Following is a 3 x 3 identity matrix:

![](img/bc8d48fdf2085fada03ec857f02d9145_380_0.png)

Note that any identity matrix is a special case of a diagonal matrix.

Identity matrices are very important and useful. MATLAB has a built-in function eye that will create an n x n identity matrix, given the value of n:

```
>> eye(5)
ans =
 1 0 0 0 0
 0 1 0 0 0
 0 0 1 0 0
 0 0 0 1 0
 0 0 0 0 1
```

Several special cases of matrices are related to diagonal matrices.

A **banded matrix** is a matrix of all 0s, with the exception of the main diagonal and other diagonals next to (above and below) the main. For example, the following matrix has 0s except for the band of three diagonals; this is a particular kind of banded matrix called a tridiagonal matrix.

![](img/bc8d48fdf2085fada03ec857f02d9145_380_1.png)

A **lower triangular matrix** has all 0s above the main diagonal. For example,

![](img/bc8d48fdf2085fada03ec857f02d9145_380_2.png)
