# PRACTICE 2.1

Think about what would be produced by the following sequence of statements and expressions, and then type them in to verify your answers:

```
pvec = 3:2:10
pvec(2) = 15
pvec(7) = 33
pvec([2:4 7])
linspace(5,11,3)
logspace(2,4,3)
```

# 2.1.2 Creating Column Vectors

One way to create a column vector is to explicitly put the values in square brackets, separated by semicolons (rather than commas or spaces):

```
>> c = [1: 2: 3; 4]
c =
 1
 2
 3
 4
```

There is no direct way to use the colon operator to get a column vector. However, any row vector created using any method can be **transposed** to result in a column vector. In general, the transpose of a matrix is a new matrix in which the rows and columns are interchanged. For vectors, transposing a row vector results in a column vector, and transposing a column vector results in a row vector. In MATLAB, the apostrophe is built in as the transpose operator.

```
>> r = 1:3;
>> c = r'
c =
 1
 2
 3
```

# 2.1.3 Creating Matrix Variables

Creating a matrix variable is simply a generalization of creating row and column vector variables. That is, the values within row are separated by either spaces or commas, and the different rows are separated by semi-colons. For example, the matrix variable `mat` is created by explicitly entering values: