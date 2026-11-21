
Thus,

```
x1 = -2
-5x2 = -5
x2 = 1
-3x3 = -9
x3 = 3
```

Here's an example of performing these substitutions using MATLAB:

```
>> a = [1 3 0 ; 2 1 3 ; 4 2 3]
a =
   1   3   0
   2   1   3
   4   2   3
>> b = [1 6 3] '
b =
   1
   6
   3
>> ab = [a b]
ab =
   1   3   0   1
   2   1   3   6
   4   2   3   3
>> ab(2,:) = ab(2,:) - 2 * ab(1,:)
ab =
   1   3   0   1
   0  -5   3   4
   4   2   3   3
>> ab(3,:) = ab(3,:) - 4 * ab(1,:)
ab =
   1   3   0   1
   0  -5   3   4
   0 -10   3  -1
>> ab(3,:) = ab(3,:) - 2 * ab(2,:)
ab =
   1   3   0   1
   0  -5   3   4
   0   0  -3  -9
>> ab(2,:) = ab(2,:) + ab(3,:)
ab =
   1   3   0   1
   0  -5   0  -5
   0   0  -3  -9
```

```
>> ab(1,:) = ab(1,:) + 3/5 * ab(2,:);
```

```
ab =
 1   0   0  -2
 0  -5   0  -5
 0   0  -3  -9
```

## 12.2.3 Reduced row echelon form

The Gauss-Jordan method results in a diagonal form; for example, for a 3 x 3 system:

![](img/bc8d48fdf2085fada03ec857f02d9145_400_0.png)

Reduced row echelon form takes this one step further to result in all 1s rather than the a's, so that the column of b's is the solution. All that is necessary to accomplish this is to scale each row.

![](img/bc8d48fdf2085fada03ec857f02d9145_400_1.png)

In other words, we are reducing [A|b] to [I|b']. MATLAB has a built-in function to do this, called rref. For example, for the previous example:

```
>> a = [1 3 0; 2 1 3; 4 2 3];
>> b = [1 6 3]';
>> ab = [a b];
>> rref(ab)
```

```
ans =
 1   0   0  -2
 0   1   0   1
 0   0   1   3
```

The solution is found from the last column, so x1 = -2, x2 = 1, and x3 = 3. To get this in a column vector in MATLAB:

```
>> x = ans(:,end)
```

```
x =
 -2
  1
  3
```

## 12.2.4 Finding a matrix inverse by reducing an augmented matrix

For a system of equations larger than a 2 x 2 system, one method of finding the inverse of a matrix A mathematically involves augmenting the matrix with an identity matrix of the same size, and then reducing it. The algorithm is:

- Augment the matrix with I: [A|I].
- Reduce it to the form [I|X]; X will be A^-1.

For example, in MATLAB we can start with a matrix, augment it with an identity matrix, and then use the rref function to reduce it.

```
>> a = [1 3 0; 2 1 3; 4 2 3];
>> rref([a eye(size(a))])
ans =
  1.0000         0         0   -0.2000   -0.6000    0.6000
       0    1.0000         0    0.4000    0.2000   -0.2000
       0         0    1.0000         0    0.6667   -0.3333
```

In MATLAB, the inv function can be used to verify the result.

```
>> inv(a)
ans =
 -0.6000  -0.6000    0.6000
  0.2000    0.2000   -0.2000
  0.4000         0    0.6667   -0.3333
```

## SUMMARY

### Common Pitfalls

- Confusing matrix multiplication and array multiplication. Array operations, including multiplication, division, and exponentiation, are performed term by term (so the arrays must have the same size); the operators are .*, ./, .\, and .^. For matrix multiplication to be possible, the inner dimensions must agree and the operator is *.

- Forgetting that to augment one matrix with another, the number of rows must be the same in each.

### Programming Style Guidelines

- Use vectorized code when performing matrix operations.

### MATLAB Functions and Commands

| diag | tril | det |
|---|---|---|
| trace | inv | rref |
| eye | dot | magic |
| triu | cross | pascal |

### MATLAB Operators

| * | matrix multiplication |
|---|---|
| \ | matrix division |

## Exercises

1. For the following matrices A, B, and C:

```
A = [1 4; 3 2]   B = [2 1 3; 1 5 6; 3 6 0]   C = [3 2 5; 4 1 2]
```

- Which are symmetric?
- For all square matrices, give their trace.
- Give the result of 3 * A.
- Give the result of A * C.
- Are there any other matrix multiplications that can be performed? If so, list them.

2. For the following vectors and matrices A, B, and C:

```
A = [4 1 -1; 2 3 0]   B = [1 4]   C = [2; 3]
```

Perform the following operations, if possible. If not, just say it can't be done!

- A * B
- B * C
- C * B
- B + C^T

3. Given the following matrices:

```
A = [3 2 1; 0 5 2; 1 0 3]   B = [2; 1; 3]   I = [1 0 0; 0 1 0; 0 0 1]
```

Perform the following MATLAB operations, if they can be done. If not, explain why.

- A + B
- B + A
- I + A
- A .* I
- trace(A)

4. Write a function issquare that will receive an array argument, and will return logical 1 for true if it is a square matrix, or logical 0 for false if it is not.

5. What is the value of the trace of an n x n identity matrix?

6. Write a function mymatdiag that will receive a matrix argument, and will return a vector consisting of the main diagonal (without using the built-in diag function). Note: This is only possible if the argument is a square matrix, so the function should first check this by calling the issquare function from Exercise 4. If the argument is a square matrix, the function will return the diagonal; otherwise, it will return an empty vector.

7. Write a function that will receive a square matrix as an input argument, and will return a row vector containing the diagonal of the matrix. If the function is called with a vector of two variables on the left side of the assignment, the function will also return the trace of the matrix. (Note: It will only return the trace if there are two variables on the left side of the assignment.) You may assume that the matrix is square. The function must preallocate the diagonal vector to the correct size.

8. Write a function randdiag that will return an n x n diagonal matrix, with random integers each in the range from Low to high on the diagonal. Three arguments are passed to the function, in the following order: the value of n, low, and high.

9. Write a function myeye to return an n x n identity matrix (without using eye).

10. Write a function myupp that will receive an integer argument n, and will return an n x n upper triangular matrix of random integers.

11. When using the Gauss elimination to solve a set of algebraic equations, the solution can be obtained through back substitution when the corresponding matrix is in its upper triangular form. Write a function istriu that receives a matrix variable and returns a logical 1 if the matrix is in upper triangular form, or a logical 0 if not. Do this problem two ways: using loops and using built-in functions.

12. Write a function to determine whether a square matrix is a diagonal matrix. This function will return logical 1 for true if it is, or logical 0 if not.

13. Write a function mymatsub that will receive two matrix arguments and will return the result of subtracting the elements in one matrix from another (by looping and subtracting term by term). It is not possible to subtract, return an empty matrix.

14. Write a function to receive a matrix and return its transpose (for more programming practice, do not use the built-in operator for the transpose).

15. We have already seen the zeros function, which returns a matrix of all 0s. Similarly, there is a function ones that returns a matrix of all 1s. (Note: No, there aren't functions called twos, threes, fifteens—just ones and zeros!) However, write a fives function that will receive two arguments for the number of rows and columns and will return a matrix with that size of all 5s.

16. The function magic(n) returns an n x n magic matrix, which is a matrix for which the sum of all rows, columns, and the diagonal are the same. Investigate this built-in function.

17. The function pascal(n) returns an n x n matrix made from Pascal's triangle. Investigate this built-in function, and then write your own.

18. Rewrite the following system of equations in matrix form:
4x1 - x2 + 3x4 = 10
-2x1 + 3x2 + x3 - 5x4 = -3
x1 + x2 - x4 + 2x4 = 2
3x1 + 2x2 - 4x3 = 4

Set it up in MATLAB and use any method to solve.

### 19. For the following $2 \times 2$ system of equations:

-3x_1 + x_2 = -4
6x_1 + 2x_2 = 4

- In MATLAB, rewrite the equations as equations of straight lines and plot them to find the intersection.
- Solve for one of the unknowns and then substitute into the other equation to solve for the other unknown.
- Find the determinant D.
- How many solutions are there? One? None? Infinite?

### 20. For the following $2 \times 2$ system of equations:

-3x_1 + x_2 = 2
-6x_1 + 2x_2 = 4

- Rewrite the equations as equations of straight lines and plot them to find the intersection.
- Solve for one of the unknowns and then substitute into the other equation to solve for the other unknown.
- Find the determinant D.
- How many solutions are there? One? None? Infinite?

### 21. Write a function to return the determinant of a $2 \times 2$ matrix.

### 22. For a $2 \times 2$ system of equations. Cramer's rule states that the unknowns x are fractions of determinants. The numerator is found by replacing the column of coefficients of the unknown by constants b. Thus,

$$x_1 = \frac{\begin{vmatrix} b_1 & a_{12} \\ b_2 & a_{22} \end{vmatrix}}{D} \quad \text{and} \quad x_2 = \frac{\begin{vmatrix} a_{11} & b_1 \\ a_{21} & b_2 \end{vmatrix}}{D}$$

Use Cramer's rule to solve the following $2 \times 2$ system of equations:

-3x_1 + 2x_2 = -1
4x_1 - 2x_2 = -2

### 23. Write a function to implement Cramer's rule (see Exercise 22).

### 24. Write a function to return the inverse of a $2 \times 2$ matrix.

### 25. Given the following $2 \times 2$ system of equations:

3x_1 + x_2 = 2
2x_1 = 4

Use all methods presented in the text to solve it, and to visualize the solution. Do all of the math by hand, and then also use MATLAB.
