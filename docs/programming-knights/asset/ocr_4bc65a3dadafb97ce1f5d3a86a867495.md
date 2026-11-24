second row has 2, etc. We still need to declare a square two dimensional array, but we will end up storing values in roughly half the array. We simply need to make sure not to access the other half.

The first value will be stored in row 0, column 0. The values on the second row will be stored in row 1, column 0 and row 1, column 1, etc. Here is a visualization of where the values will be stored in the array (without the indexes drawn in):

```
1
1   1
1   2   1
1   3   3   1
1   4   6   4   1
1   5   10  10  5   1
1   6   15  20  15  6   1
```

The upper right half of the array will remain uninitialized, which is fine since we will never need access any of those variables. The top row shows what is stored in index (0,0), the second row shows what is stored in index (1,0) and (1,1). The third row shows what is stored in index (2,0), (2,1) and (2,2), etc.

We can fill in all of the ones right after we declare the array:

```
#define SIZE 11

int pascaltr[SIZE][SIZE];
int r;

for (r=0; r<SIZE; r++) {
    pascaltr[r][0] = 1;
    pascaltr[r][r] = 1;
}
```

The key here is to realize where the ones are in the array. They are in the first column and the main diagonal. These are all the elements in the array where the second index is 0. What separates the diagonal from everything else is that the row and column are the same for each entry in the diagonal. That is why we use the indexes (r,r) in the loop above.

From this point, we must fill in the middle of the triangle. If we carefully look at the triangle, we realize that the formula for calculating an individual value is as follows:

```
pascaltr[row][col] = pascaltr[row-1][col-1] + pascaltr[row-1][col]
```

Thus, so long as we fill in the array in the proper order, we should be able to utilize what is written above almost exactly. The key is that the value in array indexes (row-1, col-1) and (row-1, col) MUST be filled in at the point in time when we try to calculate what should be stored in index (row, col). If we go through the rows in