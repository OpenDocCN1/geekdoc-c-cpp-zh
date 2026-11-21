
The first step is to augment the coefficient matrix A with b to get an augmented matrix [A|b]:

```
[1 2 2]
[2 2 6]
```

For forward elimination, we want to get a 0 in the a21 position. To accomplish this, we can modify the second line in the matrix by subtracting from it 2 * the first row.

The way we would write this ERO follows:

```
[1 2 2]   [1  2  2]
[2 2 6] R2 -> 2R1 -> R2 [0 -2  2]
```

Now, putting it back in matrix equation form:

```
[1  2] [x1]   [2]
[0 -2] [x2] = [2]
```

says that the second equation is now -2x2 = 2, so x2 = -1. Plugging into the first equation,

```
x1 + 2(-1) = 2, so x1 = 4
```

This is back substitution.

## Gauss-Jordan elimination

The Gauss-Jordan elimination method starts the same way that the Gauss elimination method does, but then instead of back substitution, the elimination continues. The Gauss-Jordan method consists of:

- Creating the augmented matrix [A|b]
- Forward elimination by applying EROs to get an upper triangular form
- Back elimination to a diagonal form that yields the solution

For a 2 x 2 system, this method would yield

```
[a11 a12 b1]   [a'11 0 b'1]
[a21 a22 b2] -> [0  a'22 b'2]
```

and for a 3 x 3 system,

```
[a11 a12 a13 b1]   [a'11 0  0  b'1]
[a21 a22 a23 b2] -> [0  a'22 0  b'2]
[a31 a32 a33 b3]   [0  0   a'33 b'3]
```

Note that the resulting diagonal form does not include the right-most column.

For example, for the 2 x 2 system, forward elimination yielded the matrix:

```
[1 2 2]
[0 -2 2]
```

Now, to continue with back elimination, we need a 0 in the $a_{12}$ position:

$\begin{bmatrix} 1 & 2 & 2 \\ 0 & -2 & 2 \end{bmatrix} r_1 + r_2 \to r_1 \begin{bmatrix} 1 & 0 & 4 \\ 0 & -2 & 2 \end{bmatrix}$

So, the solution is $x_1 = 4; -2x_2 = 2$ or $x_2 = -1$.

Here is an example of a $3 \times 3$ system:

- x_1 + 3x_2 = 1
- 2x_1 + x_2 + 3x_3 = 6
- 4x_1 + 2x_2 + 3x_3 = 3

In matrix form, the augmented matrix [A|b] is

$\begin{bmatrix} 1 & 3 & 0 & 1 \\ 2 & 1 & 3 & 6 \\ 4 & 2 & 3 & 3 \end{bmatrix}$

For forward elimination (done systematically by first getting a 0 in the $a_{21}$ position, then $a_{31}$, and finally $a_{32}$):

$\begin{bmatrix} 1 & 3 & 0 & 1 \\ 2 & 1 & 3 & 6 \\ 4 & 2 & 3 & 3 \end{bmatrix} r_2 - 2r_1 \to r_2 \begin{bmatrix} 1 & 3 & 0 & 1 \\ 0 & -5 & 3 & 4 \\ 4 & 2 & 3 & 3 \end{bmatrix} r_3 - 4r_1 \to r_3 \begin{bmatrix} 1 & 3 & 0 & 1 \\ 0 & -5 & 3 & 4 \\ 0 & -10 & 3 & -1 \end{bmatrix}$

$r_3 - 2r_2 \to r_3 \begin{bmatrix} 1 & 3 & 0 & 1 \\ 0 & -5 & 3 & 4 \\ 0 & 0 & -3 & -9 \end{bmatrix}$

For the Gauss method, this is followed by back substitution:

- -3x_3 = -9
- x_3 = 3
- -5x_2 + 3(3) = 4
- -5x_2 = -5
- x_2 = 1
- x_1 + 3(1) = 1
- x_1 = -2

For the Gauss-Jordan method, this is instead followed by back elimination:

$\begin{bmatrix} 1 & 3 & 0 & 1 \\ 0 & -5 & 3 & 4 \\ 0 & 0 & -3 & -9 \end{bmatrix} r_2 + r_3 \to r_2 \begin{bmatrix} 1 & 3 & 0 & 1 \\ 0 & -5 & 0 & -5 \\ 0 & 0 & -3 & -9 \end{bmatrix}$

$r_1 + 3/5r_2 \to r_1 \begin{bmatrix} 1 & 0 & 0 & -2 \\ 0 & -5 & 0 & -5 \\ 0 & 0 & -3 & -9 \end{bmatrix}$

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

>> ab (2,:) = ab (2,:) - 2 * ab (1,:)
ab =
  1   3   0   1
  0  -5   3   4
  4   2   3   3

>> ab (3,:) = ab (3,:) - 4 * ab (1,:)
ab =
  1   3   0   1
  0  -5   3   4
  0 -10   3  -1

>> ab (3,:) = ab (3,:) - 2 * ab (2,:)
ab =
  1   3   0   1
  0  -5   3   4
  0   0  -3  -9

>> ab (2,:) = ab (2,:) + ab (3,:)
ab =
  1   3   0   1
  0  -5   0  -5
  0   0  -3  -9
```

```
>> ab(1,:) = ab(1,:) + 3/5 * ab(2,:);
ab =
   1     0     0    -2
   0    -5     0    -5
   0     0    -3    -9
```

## 12.2.3 Reduced row echelon form

The Gauss-Jordan method results in a diagonal form; for example, for a 3 x 3 system:

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_397_0.png)

**Reduced row echelon form** takes this one step further to result in all 1s rather than the a's, so that the column of b's is the solution. All that is necessary to accomplish this is to scale each row.

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_397_1.png)

In other words, we are reducing [A|b] to [I|b']. MATLAB has a built-in function to do this, called rref. For example, for the previous example:

```
>> a = [1 3 0 2; 1 3 1 3];
>> b = [1 6 3]';
>> ab = [a b];
>> rref(ab)
ans =
   1     0     0    -2
   0     1     0     1
   0     0     1     3
```

The solution is found from the last column, so x1 = -2, x2 = 1, and x3 = 3. To get this in a column vector in MATLAB:

```
>> x = ans(:,end)
x =
   -2
    1
    3
```

## 12.2.4 Finding a matrix inverse by reducing an augmented matrix

For a system of equations larger than a 2 x 2 system, one method of finding the inverse of a matrix A mathematically involves augmenting the matrix with an identity matrix of the same size, and then reducing it. The algorithm is:

- Augment the matrix with I: [A|I].
- Reduce it to the form [I|X]; X will be A⁻¹.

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
 -0.6000   -0.6000    0.6000
  0.2000    0.2000   -0.2000
  0.4000         0   -0.3333
```

## SUMMARY

## Common Pitfalls

- Confusing matrix multiplication and array multiplication. Array operations, including multiplication, division, and exponentiation, are performed term by term (so the arrays must have the same size); the operators are .*, ./, .\, and .^. For matrix multiplication to be possible, the inner dimensions must agree and the operator is *.

- Forgetting that augment one matrix with another, the number of rows must be the same in each.

## Programming Style Guidelines

- Use vectorized code when performing matrix operations.

| diag | tril | det |
|---|---|---|
| trace | inv | rref |
| eye | dot | magic |
| triu | cross | pascal |

| * matrix multiplication |
|---|
| \ matrix division |

## Exercises

1. For the following matrices A, B, and C:

\( A = \begin{bmatrix} 1 & 4 \\ 3 & 2 \end{bmatrix} \quad B = \begin{bmatrix} 2 & 1 & 3 \\ 1 & 5 & 6 \\ 3 & 6 & 0 \end{bmatrix} \quad C = \begin{bmatrix} 3 & 2 & 5 \\ 4 & 1 & 2 \end{bmatrix} \)

- Which are symmetric?
- For all square matrices, give their trace.
- Give the result of 3 * A.
- Give the result of A * C.
- Are there any other matrix multiplications that can be performed? If so, list them.

2. For the following vectors and matrices A, B, and C:

\( A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \\ -1 & 0 \end{bmatrix} \quad B = [1 \quad 4] \quad C = \begin{bmatrix} 2 \\ 3 \end{bmatrix} \)

Perform the following operations, if possible. If not, just say it can't be done!

- A * B
- B * C
- C * B
- B + C^T

3. Given the following matrices:

\( A = \begin{bmatrix} 3 & 2 & 1 \\ 0 & 5 & 2 \\ 1 & 0 & 3 \end{bmatrix} \quad B = \begin{bmatrix} 2 \\ 1 \\ 3 \end{bmatrix} \quad I = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \)

Perform the following MATLAB operations, if they can be done. If not, explain why.

- A + B
- B * A
- I + A
- A .* I
- trace(A)

4. Write a function issquare that will receive an array argument, and will return logical 1 for true if it is a square matrix, or logical 0 for false if it is not.

5. What is the value of the trace of an n x n identity matrix?

6. Write a function mymatdiag that will receive a matrix argument, and will return a vector consisting of the main diagonal (without using the built-in diag function). Note: This is only possible if the argument is a square matrix, so the function should first check this by calling the issquare function from Exercise 4. If the argument is a square matrix, the function will return the diagonal; otherwise, it will return an empty vector.
