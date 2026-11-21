**32.** Find an *efficient* way to generate the following matrix:

```
mat =
  7   8   9  10
 12  10   8   6
```

Then, give expressions that will, for the matrix *mat*,
* refer to the element in the first row, third column
* refer to the entire second row
* refer to the first two columns

**33.** Create a \(2 \times 3\) matrix variable *mymat*. Pass this matrix variable to each of the following functions and make sure you understand the result: *fliplr*, *flipud*, and *rot90*. In how many different ways can you **reshape** it?

**34.** Create a \(4 \times 2\) matrix of all zeros and store it in a variable. Then, replace the second row in the matrix with a vector consisting of a 3 and a 6.

**35.** Create a vector *x* that consists of 20 equally spaced points in the range from \(-\pi\) to \(+\pi\). Create a y vector that is sin(x).

**36.** Create a \(3 \times 5\) matrix of random integers, each in the range from -5 to 5. Get the *sign* of every element.

**37.** Create a \(4 \times 6\) matrix of random integers, each in the range from -5 to 5; store it in a variable. Create another matrix that stores for each element the absolute value of the corresponding element in the original matrix.

**38.** Create a \(3 \times 5\) matrix of random real numbers. Delete the third row.

**39.** Create a vector variable *vec*. Find as many expressions as you can that would refer to the last element in the vector, without assuming that you know how many elements it has (i.e., make your expressions general).

**40.** Create a matrix variable *mat*. Find as many expressions as you can that would refer to the last element in the matrix, without assuming that you know how many elements, rows, or columns it has (i.e., make your expressions general).

**41.** Create a three-dimensional matrix and get its *size*.

**42.** The built-in function *clock* returns a vector that contains six elements: the first three are the current date (year, month, day) and the last three represent the current time in hours, minutes, and seconds. The seconds is a real number, but all others are integers. Store the result from *clock* in a variable called *myc*. Then, store the first three elements from this variable in a variable *today* and the last three elements in a variable *now*. Use the *fix* function on the vector variable *now* to get just the integer part of the current time.