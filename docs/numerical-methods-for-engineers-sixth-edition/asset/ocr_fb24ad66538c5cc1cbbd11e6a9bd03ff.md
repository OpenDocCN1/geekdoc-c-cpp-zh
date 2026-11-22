of A. This is actually solved as the set of equations A*X=B , a common engineering calculation.

For example, if c is a column vector with values 0.1, 1.0, and 10, the solution of A * x = c , where A has been set above, can be obtained by typing

```
c = [ 0.1 1.0 10 ];
```

```
x = A \ c
```

Try that.

# 3. Use of Built-In Functions

MATLAB and its Toolboxes have a rich collection of built-in functions. You can use on-line help to find out more about them. One of their important properties is that they will operate directly on vector and matrix quantities. For example, try

```
log(A)
```

and you will see that the natural logarithm function is applied in array style, element by element, to the matrix A. Most functions, like sqrt, abs, sin, acos, tanh, exp, operate in array fashion. Certain functions, like exponential and square root, have matrix definitions also. MATLAB will evaluate the matrix version when the letter m is appended to the function name. Try

```
sqrtm(A)
```

A common use of functions is to evaluate a formula for a series of arguments. Create a column vector t that contains values from 0 to 100 in steps of 5,

```
t = [ 0 : 5 : 100 ];
```

Check the number of items in the t array with the Length function,

```
length(t)
```

Now, say that you want to evaluate a formula y = f(t) , where the formula is computed for each value of the t array, and the result is assigned to a corresponding position in the y array. For example,

```
y = t .^ 0.34 - log10(t) + 1 ./ t
```

Done! [Note the use of the array operators adjacent decimal points.] This is similar to creating a column of the t values on a spreadsheet and copying a formula down an adjacent column to evaluate y values.

# 4. Graphics

MATLAB's graphics capabilities have similarities to those of a spreadsheet program. Graphs can be created quickly and conveniently; however, there is not much flexibility to customize them.

For example, to create a graph of the t , y arrays from the data above, enter

```
plot(t, y)
```