# How to Access a Variable within a 2D Array

To access a variable inside of a two dimensional array, both dimensions to the array have to be indexed using brackets. For example, the statement

```
grid[2][1] = 5;
```

would have the following effect:

![](bbox=[0.25, 0.24, 0.48, 0.36])

Technically, one may visualize this statement this way, or the other way (with the 5 stored in the previous row and subsequent column), but most people tend to visualize the first index as a row number and the second index as a column number. Regardless of which convention you use, the key is to be consistent with your visualization throughout a program. Since the computer doesn't really "know" the difference, in some respects, it doesn't matter. If you know what you stored in grid[2][1], then when you look at grid[2][1] again, whatever you put there will be there.

Just like one dimensional arrays, any expression of the form above with two indexes specified acts exactly like an integer variable.

# The Difference Between the First and Second Dimension

The key difference between the two dimensions has to do with how a two dimensional array is stored in memory. With the previous array, the 20 cells are stored in the following order in memory:

grid[0][0], grid[0][1], grid[0][2], grid[0][3], grid[0][4], grid[1][0], grid[1][1], grid[1][2], grid[1][3], grid[1][4], grid[2][0], grid[2][1], grid[2][2], grid[2][3], grid[2][4], grid[3][0], grid[3][1], grid[3][2], grid[3][3], grid[3][4].

Thus, all the values in the array where the first index is 0 are contiguous in memory, BUT all the values in the array where the second index is 0 are NOT contiguous in memory. This means that the five values grid[0][0], grid[0][1], grid[0][2], grid[0][3], and grid[0][4] really could form a one dimensional array of size 5. BUT, the four values grid[0][0], grid[1][0], grid[2][0] and grid[3][0] simply do NOT form a one dimensional array, because those variables are not contiguously located.

Thus, the key difference between the dimensions is that we can refer to the one dimensional array in row 0 as grid[0], but there is no way to refer to column 0 as a one dimensional array. For our current purposes we won't use this fact, but it will be important when we use both one dimensional and two dimensional arrays in functions.