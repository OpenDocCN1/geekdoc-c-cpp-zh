
## Two-Dimensional Array Example: Multiplication Table

In grade school, every child was forced to memorize the multiplication tables. One of the easiest tasks we can implement with a two dimensional array is storing and printing out a multiplication table. (Technically, we don’t need an array at all to print out this table, but it is being used here to show a basic example of how an array can be used to store information.) In each element of the array, we want to store the product of the row number and column number. Here is the code to do this:

```
#define SIZE 10

int row,col;
int multitable[SIZE][SIZE];

for (row=0; row<SIZE; row++)
    for (col=0; col<SIZE; col++)
        multitable[row][col] = (row+1)*(col+1);
```

One has been added to the row and column because there is no need to have a row or column for multiplying by 0.

Also notice that the double for loop structure naturally iterates through each element of the array, first going to each item in row 0, then row 1, then row 2, etc. If you are having trouble visualizing what is happening, consider running the following segment of code, which should elucidate the order in which this loop structure goes through rows and columns:

```
int row,col;

for (row=0; row<SIZE; row++) {
    for (col=0; col<SIZE; col++)
        printf("(%d,%d) ", row, col);
    printf("\n");
}
```

In particular, when this segment of code is run, the output is as follows:

```
(0,0) (0,1) (0,2) (0,3) (0,4) (0,5) (0,6) (0,7) (0,8) (0,9)
(1,0) (1,1) (1,2) (1,3) (1,4) (1,5) (1,6) (1,7) (1,8) (1,9)
(2,0) (2,1) (2,2) (2,3) (2,4) (2,5) (2,6) (2,7) (2,8) (2,9)
(3,0) (3,1) (3,2) (3,3) (3,4) (3,5) (3,6) (3,7) (3,8) (3,9)
(4,0) (4,1) (4,2) (4,3) (4,4) (4,5) (4,6) (4,7) (4,8) (4,9)
(5,0) (5,1) (5,2) (5,3) (5,4) (5,5) (5,6) (5,7) (5,8) (5,9)
(6,0) (6,1) (6,2) (6,3) (6,4) (6,5) (6,6) (6,7) (6,8) (6,9)
(7,0) (7,1) (7,2) (7,3) (7,4) (7,5) (7,6) (7,7) (7,8) (7,9)
(8,0) (8,1) (8,2) (8,3) (8,4) (8,5) (8,6) (8,7) (8,8) (8,9)
(9,0) (9,1) (9,2) (9,3) (9,4) (9,5) (9,6) (9,7) (9,8) (9,9)
```

Considering the original code segment, what happens is that each of the indexes on the previous page gets filled with the value (row+1)*(col+1). Thus, the values in this array are as follows:

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 |
| 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 |
| 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 | 50 |
| 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 |
| 7 | 14 | 21 | 28 | 35 | 42 | 49 | 56 | 63 | 70 |
| 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 |
| 9 | 18 | 27 | 36 | 45 | 54 | 63 | 72 | 81 | 90 |
| 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 |

The indexes have not been written above, but they start at 0 and end at 9 for both the rows (first index) and columns (second index).

When we want to print the table out, the one item we must consider is that we need to print a newline character at the end of each row. (This was an idea we saw when we printed out designs with stars.) Assume the variables from above are declared:

```
for (row=0; row<SIZE; row++) {
    for (col=0; col<SIZE; col++)
        printf("%d\t", multitable[row][col]);
    printf("\n");
}
```

If we want to make the table more fancy, with row and column headers, we have to print out the column headers first, then, as we print each row, print the row header first. This adds a bit of complexity to our solution, but none of the parts of this solution are any more complicated than the solution above.

The entire program that solves this problem is below. Note that the percent code %4d simply indicates that we want a field width of 4 characters, left-justified.

```
#include <stdio.h>

#define SIZE 10

int main() {
    int row,col;
    int multitable[SIZE][SIZE];

    // Store the table.
    for (row=0; row<SIZE; row++)
        for (col=0; col<SIZE; col++)
            multitable[row][col] = (row+1)*(col+1);

    // Print out the column headers.
    printf( " *");
    for (col=1; col<=SIZE; col++)
        printf("%4d", col);

    // Go through each row.
    for (row=0; row<SIZE; row++) {
        // Print out the row header.
        printf("%4d", row+1);

        // Print out each value on this row.
        for (col=0; col<SIZE; col++)
            printf("%4d", multitable[row][col]);

        // Go to the next row.
        printf("\n");
    }

    return 0;
}
```

## Two-Dimensional Array Example: Pascal's Triangle

While teaching students the binomial formula for expanding binomials raised to a power, teachers typically show students Pascal's Triangle. Just by repeatedly adding numbers in a triangle, the relatively complicated values known as binomial coefficients can easily be calculated. Here are the first few rows of the triangle:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_335_0.png)

As can easily be seen, the outside of the triangle is formed with 1s and all other numbers are determined by adding the two numbers in the previous row directly above the number.⁶

The difference between this grid and a regular multiplication table is that each row doesn't have the same number of values. The first row has 1 value, the second row has 2, etc. We still need to declare a square two dimensional array, but we will end up storing values in roughly half the array. We simply need to make sure not to access the other half.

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

int pascaltri[SIZE][SIZE];
int r;

for (r=0; r<SIZE; r++) {
    pascaltri[r][0] = 1;
    pascaltri[r][r] = 1;
}
```

The key here is to realize where the ones are in the array. They are in the first column and the main diagonal. These are all the elements in the array where the second index is 0. What separates the diagonal from everything else is that the row and column are the same for each entry in the diagonal. That is why we use the indexes (r,r) in the loop above.

From this point, we must fill in the middle of the triangle. If we carefully look at the triangle, we realize that the formula for calculating an individual value is as follows:

```
pascaltri[row][col] = pascaltri[row-1][col-1] + pascaltri[row-1][col]
```

Thus, so long as we fill in the array in the proper order, we should be able to utilize what is written above almost exactly. The key is that the value in array indexes (row-1, col-1) and (row-1, col) MUST be filled in at the point in time when we try to calculate what should be stored in index (row, col). If we go through the rows in increasing numerical order, this should happen just fine, since all the values on row-1 will get filled in before we ever touch row.

```
#include <stdio.h>
#define SIZE 11
int main() {
    int pascaltri[SIZE][SIZE];
    int r, c;
    // Initialize beginning and end of each
    // row to 1.
    for (r=0; r<SIZE; r++) {
        pascaltri[r][0] = 1;
        pascaltri[r][r] = 1;
    }
    // Fill in the table.
    for (r=2; r<SIZE; r++)
        for (c=1; c<r; c++)
            pascaltri[r][c] = pascaltri[r-1][c-1] +
            pascaltri[r-1][c];
    // Loop through each row of the table.
    for (r=0; r<SIZE; r++) {
        // Loop through each value of the row.
        for (c=0; c<=r; c++)
            printf("%4d ", pascaltri[r][c]);
        // Go to the next line.
        printf("\n");
    }
    return 0;
}
```

In this solution, notice the bounds of the double loop structure. We start r at 2 because row 0 and row 1 have already fully been filled out. We start c at 1 because c = 0 has already been filled out. Also, we stop the inner loop when c < r because c = r has also already been filled out. Notice that because the order in which we fill out the array, pascaltri[r-1][c-1] and pascaltri[r-1][c] have both already been calculated before we used them to calculate pascaltri[r][c]. The best way to visualize what this program does is to run it.
