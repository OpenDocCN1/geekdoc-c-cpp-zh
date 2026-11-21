
The expression `newvec(5)` would be pronounced "newvec sub 5," where sub is short for subscript. A subset of a vector, which would be a vector itself, can also be obtained using the colon operator. For example, the following statement would get the fourth through sixth elements of the vector `newvec`, and store the result in a vector variable `b`:

```
>> b = newvec(4:6)
b =
  7   9   3
```

Any vector can be used for the indices into another vector, not just one created using the colon operator. For example: the following would get the first, fifth, and tenth elements of the vector `newvec`:

```
>> newvec([1 5 10])
ans =
  1   9   15
```

The vector [1 5 10] is called an `index vector`; it specifies the indices in the original vector that are being referenced.

The value stored in a vector element can be changed by specifying the index or subscript. For example, to change the second element from the preceding vector `b` to now store the value 11 instead of 9:

```
>> b(2) = 11
b =
  7   11   3
```

By referring to an index that does not yet exist, a vector can also be extended. For example, the following creates a vector that has three elements. By then assigning a value to the fourth element, the vector is extended to have four elements.

```
>> rv = [3 55 11]
rv =
  3   55   11
```

```
>> rv(4) = 2
rv =
  3   55   11   2
```

If there is a gap between the end of the vector and the specified element, 0s are filled in. For example, the following extends the variable `rv` again:

```
>> rv(6) = 13
rv =
  3   55   11   2   0   13
```

As we will see later, this is actually not very efficient because it can take extra time.

## PRACTICE 1.6

Think about what would be produced by the following sequence of statements and expressions, and then type them in to verify your answer:

```
pv = 2:2:8
pv(4) = 33
pv(6) = 11
prac = pv([3:5])
linspace(4,12,3)
```

## 1.6.2 Creating column vectors

One way to create a column vector is to explicitly put the values in square brackets, separated by semicolons (rather than commas or spaces):

```
>> c = [1; 2; 3; 4]
c =
1
2
3
4
```

There is no direct way to use the colon operator to get a column vector. However, any row vector created using any method can be *transposed* to result in a column vector. In general, the transpose of a matrix is a new matrix in which the rows and columns are interchanged. For vectors, transposing a row vector results in a column vector, and transposing a column vector results in a row vector. A built-in operator, the apostrophe, in MATLAB will transpose.

```
>> r = 1:3;
>> c = r'
c =
1
2
3
```

## 1.6.3 Creating matrix variables

Creating a matrix variable is simply a generalization of creating row and column vector variables. That is, the values within a row are separated by either spaces or commas, and the different rows are separated by semicolons. For example, the matrix variable *mat* is created by explicitly typing values:

```
>> mat = [4 3 1 ; 2 5 6]
mat =
4 3 1
2 5 6
```

There must always be the same number of values in each row. If you attempt to create a matrix in which there are different numbers of values in the rows, the result will be an error message, such as in the following:

```
>> mat = [3 5 7; 1 2]
??? Error using ==> vertcat
CAT arguments dimensions are not consistent.
```

Iterators can also be used for the values in the rows using the colon operator. For example:

```
>> mat = [2:4; 3:5]
mat =
 2   3   4
 3   4   5
```

Different rows in the matrix can also be specified by hitting the Enter key after each row instead of typing a semicolon when entering the matrix values, as in:

```
>> newmat = [2 6 88
33 5 2]
newmat =
 2    6   88
 33   5    2
```

Matrices of random numbers can be created using the rand function. If a single value n is passed to rand, an n x n matrix will be created, or passing two arguments will specify the number of rows and columns:

```
>> rand(2)
ans =
 0.2311    0.4860
 0.6068    0.8913
```

```
>> rand(1,3)
ans =
 0.7621    0.4565    0.0185
```

Matrices of random integers can be generated using round, as previously demonstrated:

```
>> round(rand(2,2)*10)
ans =
 1   9
 4   8
```

MATLAB also has several functions that create special matrices. For example, the zeros function creates a matrix of all zeros, and the ones function creates a matrix of all ones. Like rand, either one argument can be passed (which will be both the number of rows and columns), or two arguments (first the number of rows and then the number of columns).

```
>> zeros(3)
ans =
0 0 0
0 0 0
0 0 0
```

```
>> ones(2,4)
ans =
1 1 1 1
1 1 1 1
```

Examples of other special matrix functions appear in Chapter 12.

## Referring to and modifying matrix elements

To refer to matrix elements, the row and then the column subscripts are given in parentheses (always the row first and then the column). For example, this creates a matrix variable mat and then refers to the value in the second row, third column of mat:

```
>> mat = [2:4; 3:5]
mat =
2 3 4
3 4 5
```

```
>> mat(2,3)
ans =
5
```

This is called subscripted indexing; it uses the row and column subscripts. It is also possible to refer to a subset of a matrix. For example, this refers to the first and second rows, second and third columns:

```
>> mat(1:2,2:3)
ans =
3 4
4 5
```

Using a colon for the row subscript means all rows, regardless of how many, and using a colon for the column subscript means all columns. For example, this refers to all columns within the first row, or in other words the entire first row:

```
>> mat(1,:)
ans =
2 3 4
```

This refers to the entire second column:

```
>> mat(:, 2)
ans =
 3
 4
```

If a single index is used with a matrix, MATLAB **unwinds** the matrix column by column. For example, for the matrix intmat created here, the first two elements are from the first column, and the last two are from the second column:

```
>> intmat = [100 77; 28 14]
intmat =
 100   77
  28   14
```

```
>> intmat(1)
ans =
 100
```

```
>> intmat(2)
ans =
 28
```

```
>> intmat(3)
ans =
 77
```

```
>> intmat(4)
ans =
 14
```

This is called **linear indexing**. It is usually much better style when working with matrices to use subscripted indexing.

An individual element in a matrix can be modified by assigning a new value to it.

```
>> mat = [2:4; 3:5];
>> mat(1,2) = 11
mat =
 2   11   4
 3    4   5
```

An entire row or column could also be changed. For example, the following replaces the entire second row with values from a vector.

```
>> mat(2,:) = 5:7
mat =
 2   11   4
 5    6   7
```

> **Note**
> Since the entire row is being modified, a vector with the correct length must be assigned.

To extend a matrix, an individual element could not be added since that would mean there is no longer the same number of values in every row. However, an entire row or column could be added. For example, the following would add a fourth column to the matrix.

```
>> mat(:,4) = [9 2]'
mat =
  2   11   4   9
  5    6   7   2
```

Just as we saw with vectors, if there is a gap between the current matrix and the row or column being added, MATLAB will fill in with zeros.

```
>> mat(4,:) = 2:2:8
mat =
  2   11   4   9
  5    6   7   2
  0   0   0   0
  2   4   6   8
```

## 1.6.4 Dimensions

The length and size functions in MATLAB are used to find dimensions of vectors and matrices. The length function returns the number of elements in a vector. The size function returns the number of rows and columns in a vector or matrix. For example, the following vector vec has four elements so its length is 4. It is a row vector, so the size is 1 x 4.

```
>> vec = -2:1
vec =
 -2  -1   0   1
```

```
>> length(vec)
ans =
  4
```

```
>> size(vec)
ans =
  1   4
```

To create the following matrix variable mat, iterators are used on the two rows and then the matrix is transposed so that it has three rows and two columns, or in other words the size is 3 x 2.

```
>> mat = [1:3; 5:7]'
mat =
  1   5
  2   6
  3   7
```
