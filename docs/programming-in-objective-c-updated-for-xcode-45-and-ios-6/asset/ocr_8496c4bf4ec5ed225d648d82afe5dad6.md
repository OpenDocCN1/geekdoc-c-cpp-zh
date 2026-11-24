the original array, not a copy of the array.Therefore, when the function or method returns, these changes remain in effect.

# Multidimensional Arrays

You can pass a multidimensional array element to a function or method just as any ordinary variable or single-dimensional array element can. The statement

```
result = squareRoot (matrix[j]);
```

calls the squareRoot function, passing the value contained in matrix[j] [j] as the argument.

You can pass an entire multidimensional array as an argument the same way you do with a single-dimensional array:You simply list the name of the array. For example, if the matrix measuredValues is declared to be a two-dimensional array of integers, you can use the Objective-C statement

```
scalarMultiply (measuredValues, constant);
```

to invoke a function that multiplies each element in the matrix by the value of constant. This implies, of course, that the function itself can change the values contained inside the measuredValues array. The discussion pertaining to this topic for single-dimensional arrays also applies here:An assignment made to any element of the formal parameter array inside the function makes a permanent change to the array that was passed to the function.

We mentioned that, when declaring a single-dimensional array as a formal parameter, you don't need the actual dimension of the array.You simply use a pair of empty brackets to inform the Objective-C compiler that the parameter is an array.This does not totally apply in the case of multidimensional arrays. For a two-dimensional array you can omit the number of rows in the array, but the declaration must contain the number of columns in the array. The declarations

```
int arrayValues[100][50]
```

and

```
int arrayValues[50][50]
```

are both valid declarations for a formal parameter array called arrayValues that contains 100 rows by 50 columns. However, the declarations

```
int arrayValues[100][]
```

and

```
int arrayValues[][]
```

are not valid because you must specify the number of columns in the array.