# PRACTICE 1.6

Think about what would be produced by the following sequence of statements and expressions, and then type them in to verify your answer:

```
pv = 2:2:8
pv(4) = 33
pv(6) = 11
prac = pv([3:5])
linspace(4, 12, 3)
```

# 1.6.2 Creating column vectors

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

# 1.6.3 Creating matrix variables

Creating a matrix variable is simply a generalization of creating row and column vector variables. That is, the values within a row are separated by either spaces or commas, and the different rows are separated by semicolons. For example, the matrix variable *mat* is created by explicitly typing values:

```
>> mat = [4 3 1 ; 2 5 6]
mat =
   4   3   1
   2   5   6
```