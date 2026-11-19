Each element cij = aij + bij. Write a test program that prompts the user to enter two 3 x 3 matrices and displays their addition. Here is a sample run:

```
Enter matrix1: 1 2 3 4 5 6 7 8 9
Enter matrix2: 0 2 4 1 4 5 2 1 1 4 3 5 2
The addition of the matrices is
1 2 3   0 2 4   1 4 7
4 5 6 + 1 4 5 2.2 = 5 9 5 8.2
7 8 9   1 1 4 3 5.2 8.1 12.3 14.2
```

# **8.6. (Financial application: compute tax)

Rewrite Listing 3.3, ComputeTax.cpp, using arrays. For each filing status, there are six tax rates. Each tax rate is applied to a certain amount of taxable income. For example, from the taxable income of $400,000 for a single filer, $8,350 is taxed at 10%, (33,950-8350) at 15%, (82,250–33,950) at 25%, (171,550–82,550) at 28%, (372,550–82,250) at 33%, and (400,000–372,950) at 36%. The six rates are the same for all filing statuses, which can be represented in the following array:

```
double rates[] = {0.10, 0.15, 0.25, 0.28, 0.33, 0.36};
```

The brackets for each rate for all the filing statuses can be represented in a two-dimensional array as follows:

```
int brackets[4][5] =
{
{8350, 33950, 82250, 171550, 372950}, // Single filer
{16700, 67900, 137050, 20885, 372950}, // Married jointly
// or qualifying
{8350, 33950, 68525, 104425, 186475}, // Married separately
{11950, 45500, 117450, 190200, 372950}, // Head of household
};
```

Suppose the taxable income is $400,000 for single filers. The tax can be computed as follows:

```
tax = brackets[0][0] * rates[0] +
(brackets[0][1] - brackets[0][0]) * rates[1] +
(brackets[0][2] - brackets[0][1]) * rates[2] +
(brackets[0][3] - brackets[0][2]) * rates[3] +
(brackets[0][4] - brackets[0][3]) * rates[4] +
(400000 - brackets[0][4]) * rates[5];
```

# **8.7. (Explore matrix)

Write a program that randomly fills in 0s and 1s into a 4-by-4 square matrix, prints the matrix, and finds the rows, columns, and diagonals with all 0s or 1s. Here is a sample run of the program:

```
0111
0000
0100
1111
All 0's on row 1
All 1's on row 3
No same numbers on a column
No same numbers on the major diagonal
No same numbers on the sub-diagonal
```