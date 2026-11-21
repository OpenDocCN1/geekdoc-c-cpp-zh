one that stores the hours worked and another that stores the hourly rates. Then, use the array multiplication operator to create a vector, storing in the new vector the total pay for every employee.

# 11. Write a function repvec that receives a vector and the number of times each element is to be duplicated. The function should then return the resulting vector. Do this problem using built-in functions only. Here are some examples of calling the function:

```
>> repvec(5:-1:2)
ans =
 5 5 4 4 3 3 2 2 1 1

>> repvec([0 1 0],3)
ans =
 0 0 0 1 1 1 0 0 0
```

# 12. The mathematician Euler proved the following:

$$
\frac{\pi^2}{6} = 1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \dots
$$

Rather than finding a mathematical proof for this, try to verify whether the conjecture seems to be true or not. (Note: Two basic ways to approach this are choosing a number of terms to add or loop until the sum is close to $\pi^2/6$.)

When working with images, it is often necessary to “crop” one image to match the size of another. Images are represented very simply in MATLAB as matrices of numbers. However, these matrices are quite large. Depending on the resolution, the number of rows and columns could easily be in the thousands. It is therefore extremely important when working with image matrices to vectorize the code.

# 13. Write a script that will read from a file oldfile.dat into a matrix. It will create a square matrix (same number of rows and columns) by deleting rows or columns as necessary, and then write this new square matrix to a new file called squarefile.dat. For example, if the original matrix is 4 x 6, the new matrix would be created by deleting the fifth and sixth columns to result in a 4 x 4 matrix. Another example: If the original matrix is 3 x 3, the third row would be deleted to result in a 2 x 2 matrix. The script should be general and work regardless of the size of the original file and should not use any loops or if statements. Create the data file first.

# 14. A file called hightemp.dat was created some time ago that stores, on every line, a year followed by the high temperature at a specific site for each month of that year. For example, the file might look like this:

| 89 | 42 | 49 | 55 | 72 | 63 | 68 | 77 | 82 | 76 | 67 |
| 90 | 45 | 50 | 56 | 59 | 62 | 68 | 75 | 77 | 75 | 66 |
| 91 | 44 | 43 | 60 | 60 | 60 | 65 | 69 | 74 | 70 | 70 |
| etc. | | | | | | | | | | |