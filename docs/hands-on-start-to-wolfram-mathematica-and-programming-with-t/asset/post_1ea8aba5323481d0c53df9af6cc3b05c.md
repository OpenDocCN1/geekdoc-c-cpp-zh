
Commands like **RandomInteger** and **RandomReal** can produce multidimensional output, making them suitable for generating random matrices. Both commands can accept a first argument that gives the command the upper and lower bounds for the random number generation, and a second argument that specifies the dimensions of a matrix. The following command generates a 5 × 5 matrix with integer values from 0 to 10.

```
mat3 = RandomInteger[{0, 10}, {5, 5}];
MatrixForm[mat3]
```

| 3 | 4 | 8 | 6 | 1 |
|---|---|---|---|---|
| 4 | 5 | 9 | 9 | 8 |
| 6 | 8 | 9 | 4 | 10 |
| 10 | 5 | 6 | 3 | 1 |
| 5 | 9 | 6 | 4 | 6 |

There are special commands like **ConstantArray** and **DiagonalMatrix** that mirror the behavior of the Insert > Table/Matrix menu, along with commands to construct identity matrices, matrices with special structures and matrices that correspond to geometric operations like rotation and scaling.

```
MatrixForm[ConstantArray[10, {4, 4}]]
```

| 10 | 10 | 10 | 10 |
|---|---|---|---|
| 10 | 10 | 10 | 10 |
| 10 | 10 | 10 | 10 |
| 10 | 10 | 10 | 10 |

```
MatrixForm[DiagonalMatrix[{1, 2, 3, 4}]]
```

| 1 | 0 | 0 | 0 |
|---|---|---|---|
| 0 | 2 | 0 | 0 |
| 0 | 0 | 3 | 0 |
| 0 | 0 | 0 | 4 |

Finally, matrices can be constructed by importing multidimensional data, such as data from a spreadsheet. Here, the **Import** command is used to bring in the contents of a CSV file from a URL. The CSV file contains data arranged in a tabular manner and can be visualized as a matrix.

```
mat4 = Import["http://www.handsontstart.com/RandomMatrix.csv"];
```

```
MatrixForm[mat4]
```

| 42 | 30 | 3 | 3 | 45 | 44 | 78 | 1 | 16 | 66 |
|---|---|---|---|---|---|---|---|---|---|
| 72 | 54 | 30 | 94 | 60 | 75 | 23 | 92 | 49 | 41 |
| 69 | 100 | 34 | 51 | 56 | 55 | 7 | 47 | 30 | 20 |
| 76 | 9 | 20 | 13 | 49 | 78 | 18 | 68 | 38 | 54 |
| 71 | 51 | 37 | 21 | 68 | 8 | 91 | 51 | 22 | 91 |
| 99 | 22 | 92 | 78 | 88 | 66 | 69 | 61 | 96 | 96 |
| 52 | 44 | 18 | 87 | 42 | 60 | 7 | 53 | 93 | 15 |
| 95 | 79 | 94 | 71 | 75 | 93 | 69 | 95 | 17 | 84 |
| 11 | 40 | 40 | 4 | 15 | 99 | 79 | 68 | 89 | 52 |
| 89 | 29 | 55 | 95 | 6 | 33 | 83 | 77 | 86 | 18 |

> We will cover importing files in much greater detail in Chapter 19: Importing and Exporting Data.

## Working with Parts of Matrices

Lists are important constructs in the Wolfram Language, and there are many commands devoted to extracting parts of lists, including extraction of individual elements. One of the most commonly used commands is **Part** or `[[ ]]`, which is its shorthand notation. **Part**[**list**, **n**] or **list**[**n**] can be used to extract the $n^{th}$ element from a list.

```
myList = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
Part[myList, 5]
myList[[5]]
```

5
5

> The [[ and ]] symbols can be entered with Esc [[ Esc and Esc ]] Esc. You can use [[ and ]] instead. Entering the command as **Part**[**list**, **n**], **list**[**n**], or **list**[**n**] will all do the same thing. Using the special [[ ]] symbols makes it easier to distinguish between brackets that refer to extracting elements from a list and brackets that are being used to surround arguments of other functions.

**Part** can be used with **Span** to extract a range of values. **Span** uses `;;` as a shorthand form, so using `1;;5` will extract the first five elements of a list.

```
Part[myList, 1 ;; 5]
```

```
{1, 2, 3, 4, 5}
```

```
myList[[1 ;; 5]]
```

```
{1, 2, 3, 4, 5}
```

It is very common to need to extract the first _n_ elements of a list, so there is a special command, **Take**, that does this. The arguments for **Take** are a list and an index value, and it returns the first _n_ elements of the list, up to the index value.

```
Take[myList, 5]
```

```
{1, 2, 3, 4, 5}
```

**Take** can also be given a range by passing a list as its second argument. The following example takes values at positions 3 through 6.

```
Take[myList, {3, 6}]
```

```
{3, 4, 5, 6}
```

**Take** can be used on matrices to extract entire columns or rows. The syntax for this form of the command is to give a row or list of rows as the second argument and a column or list of columns as the third argument. **All** can be substituted as a shorthand notation to request all rows or all columns.

The following command returns the result of taking the first two rows of a matrix and all the columns in those rows. This is equivalent to taking the first two rows of the matrix.

```
Take[{1 2 3; 4 5 6; 7 8 9}, 2]
```

```
{{1, 2, 3}, {4, 5, 6}}
```

```
Take[{{1 2 3}, {4 5 6}, {7 8 9}}, 2, All] // MatrixForm
```

| 1 | 2 | 3 |
|---|---|---|
| 4 | 5 | 6 |

The order of the arguments is reversed in the following command, which returns the result of taking all the rows for the first two columns of a matrix. This is equivalent to taking the first two columns of the matrix.

```
Take[{{1 2 3}, {4 5 6}, {7 8 9}}, All, 2] // MatrixForm
```

| 1 | 2 |
|---|---|
| 4 | 5 |
| 7 | 8 |

You can actually get away with not using the All for the column specification with Take. You can use both Take[matrix, 2] and Take[matrix, 2, All] to accomplish the same thing, but using both parameters can remove some ambiguity for readers of your code, and it is the approach that we authors recommend.

Some additional commands useful for working with matrices are Diagonal, which returns a list of elements along the diagonal, and Transpose, which interchanges rows and columns.

```
Diagonal[{{1 2 3}, {4 5 6}, {7 8 9}}] // MatrixForm
```

| 1 |
|---|
| 5 |
| 9 |

```
Transpose[{{1 2 3}, {4 5 6}}] // MatrixForm
```

| 1 | 4 |
|---|---|
| 2 | 5 |
| 3 | 6 |

The **Transpose** command uses `^` as a shorthand form. The shorthand form can be entered with the escape sequence `Esc tr Esc`.

```
(1 2 3; 4 5 6)// MatrixForm
```

| 1 | 4 |
|---|---|
| 2 | 5 |
| 3 | 6 |

When working with matrices, it can be a common practice to use the **Postfix** operator `//` with **MatrixForm** to print results in a two-dimensional layout. Care must be taken, however, when assigning matrices to variables, since postfix operations will be applied _before_ the variable assignment is made, and this can cause problems; other commands will expect nested lists to be given as arguments, and arguments wrapped in display forms like **MatrixForm** will not be accepted.

The moral of this story is: Keep form-printing functions, like **MatrixForm** and `TableForm`, away from variable assignments. Assign the value to the variable, and then apply the printing function to the variable on a separate line or in a separate input cell.

```
mat3 = {1 2 3; 4 5 6};
```

```
MatrixForm[mat3]
```

| 1 | 4 |
|---|---|
| 2 | 5 |
| 3 | 6 |

## Matrix Operations

The Wolfram Language has commands for standard linear algebra operations like inverses, row reduction, determinants, traces and eigenvalues. **Inverse** takes a matrix as its argument and returns its inverse.

```
Inverse[{
  9 4 3 2
  4 6 7 0
  3 0 10 0
  2 6 2 6
}]
```

{{1/7, -1/21, 0, -1/21}, {-19/420, 229/1260, -7/60, 19/1260},
{3/70, 1/70, 1/10, 1/70}, {-1/70, 43/252, 1/12, 41/252}}

Inverse may give exact output, so N can be used to get a numerical approximation. The following example gets a five-digit approximation for an inverse and then uses MatrixForm to format the output as a matrix.

```
N[Inverse[{
  9 4 3 2
  4 6 7 0
  3 0 10 0
  2 6 2 6
}], 5] // MatrixForm
```

| 0.14286 | -0.047619 | 0 | -0.047619 |
|---|---|---|---|
| -0.045238 | 0.18175 | -0.11667 | 0.015079 |
| -0.042857 | 0.014286 | 0.10000 | 0.014286 |
| 0.011905 | -0.17063 | 0.083333 | 0.16270 |

RowReduce can be used to transform matrices into reduced row echelon form.

```
RowReduce[{
  1 2 3 4
  5 6 7 8
  9 10 11 12
  13 14 15 16
}] // MatrixForm
```

| 1 | 0 | -1 | -2 |
|---|---|---|---|
| 0 | 1 | 2 | 3 |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 |

Row reduction is sometimes used to find a solution to a matrix equation, but there is also a built-in command, LinearSolve, that can be used for this. LinearSolve takes components m and b and returns x such that the equation m.x = b holds true. First, variable assignments are made to store a matrix and a vector.

```
m = {
  1 9 8
  1 2 7
  3 8 4
};
b = {10, 15, 20};
```

LinearSolve is used to find a solution to the equation. The following example stores the solution in a new variable, x.

```
x = LinearSolve[m, b]
```

```
{ 80/11, -10/11, 15/11 }
```

The solution can be verified with substitution. The dot product of m and x should equal b, and it does.

```
m.x == b
```

True

> Could Solve be used instead of LinearSolve? The answer is yes, but Solve requires the vector to be given explicitly, which is a little clunky. However, with the variables for m, b and x defined as in the previous examples, you can use the Solve command in the form of Solve[m.{x1,x2,x3}==b,{x1,x2,x3}] to get the same result as you would from using LinearSolve.

LinearSolve can also be used when the right-hand side of the equation is a matrix instead of a vector.

```
m = ( 1 9 8 ;
     1 2 7 ;
     3 8 4 );
```

```
b = ( 6 5 ;
     4 3 ;
     2 1 );
```

```
x = LinearSolve[m, b];
```

```
MatrixForm[x]
```

| -82/121 | -109/121 |
|---|---|
| 24/121 | 26/121 |
| 121/74 | 121/60 |
| 74/121 | 60/121 |
