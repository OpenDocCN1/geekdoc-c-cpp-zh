Now that we can invert a matrix, we can find A^-1. Since A^-1 A = I then A^-1 (AX) = (A^-1 A) X = IX = X. With this knowledge, we can find the solution to our system of equations.

AX = K
A^-1 (AX) = A^-1 K
X = A^-1 K

# EXAMPLE 19.22

Use the inverse of the coefficient matrix to solve the linear system

{
2x + 3y = 5
3x + 5y = 9
}

SOLUTION We can think of this as the matrix equation AX = K, with A = [2 3; 3 5], X = [x; y], and K = [5; 9].

# Using a calculator

On a TI-83 or TI-84 you cannot name a matrix K, so we will use C, for constant. Figure 19.3a shows that the solution to this matrix is X = A^-1 C = [-2; 3]

![](bbox=[0.1, 0.4, 0.3, 0.52])

# Using a spreadsheet

We can think of this as the matrix equation AX = K with A = [2 3; 3 5], X = [x; y], and K = [5; 9], as shown in Figure 19.3b.

To multiply two matrices, we use the MMULT function. The MMULT function returns an array (or list) of numbers, so again we must use the INDEX function to obtain each individual cell.

We know the result of the multiplication is a 2 x 1 matrix. So, move the cursor to Cell C7 and enter the appropriate function (see Figure 19.3c). Repeating this is Cell C8, we get the second value in the answer.

The result, shown in Figure 19.3d, means that x = -2 and y = 3.

| | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| | Matrix A: | 2 | 3 | | | |
| | | 3 | 5 | | | |
| | Matrix A^-1: | 5 | -3 | | Matrix K: | 5 |
| | | -3 | 2 | | | 9 |

| | B | C | D | E | F |
|---|---|---|---|---|---|
| | fx =INDEX(MMULT(C4:D5,G4:G5),1,1) | | | | |
| | | | | | |
| | X=A^-1 K: | -2 | | | |

| | B | C | D | E | F |
|---|---|---|---|---|---|
| | fx =INDEX(MMULT(C4:D5,G4:G5),2,1) | | | | |
| | | | | | |
| | X=A^-1 K: | -2 | 3 | | | |