
## Two-Dimensional Array Example: Magic Squares

A Magic Square of size n by n is a square that contains each of the numbers 1, 2, 3, ..., n² exactly once and has the sum of the numbers in each of its rows, columns and diagonals equal to the same thing. (If you do a bit of math, you find out that each row, column and diagonal must add to n(n² + 1)/2.)

Here is an example of a 3x3 magic square:

| 8 | 1 | 6 |
|---|---|---|
| 3 | 5 | 7 |
| 4 | 9 | 2 |

We will develop a program that reads in a potential 3x3 magic square and then determines whether or not it is indeed a magic square.

Here are our major tasks:

- (1) Reading in the values of the square into a 3x3 integer array.
- (2) Checking to see if each number from 1 through 9 is stored in the square exactly once.
- (3) Checking if the sum of each row, column and diagonal is equal to 15.

The first can be done with a double for loop, which reads each item into successive spots in our 3x3 array.

The second task itself needs an auxiliary array which stores how many of each number from 1 through 9 we've seen. This idea should seem familiar. It is nothing but a frequency array, just like the ones we've seen in previous examples in the one dimensional array chapter. In the beginning our frequency array will look like this:

| index | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

In order for our values to create a real Magic Square, we must have the frequency array look like this after we go through our numbers:

| index | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| value | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

In particular, we must look into each cell of our magic square, take that number, and add one to our index in our frequency array. (Essentially, the value stored in one array is used as an index into the other array.)

Finally, if it turns out that each number is stored in the square exactly once, we must turn to task #3.

We have to check the following:

- 3 rows
- 3 columns
- 2 diagonals

One way to do this would be eight separate if statements.

While this is feasible, we would like a solution that would be easy to extend to 4x4 magic squares, or larger magic squares.

Our key idea will be to use a loop. The basic set up will be as follows:

```
for (i=0; i<3; i++) {
  // Checks if row i adds up to 15.
}
```

Now, our problem boils down to determining if row i does add up to 15. Here's how to do it:

```
sum = 0;
for (j=0; j<3; j++)
  sum = sum + square[i][j];

if (sum != 15)
  checksquare = 0;
```

Note: when we set checksquare to 0, we are indicating that our square is NOT a Magic Square. Here are the three row checks put together:

```
for (i=0; i<3; i++) {
  // Checks if row i adds up to 15.
  sum = 0;
  for (j=0; j<3; j++)
    sum = sum + square[i][j];

  if (sum != 15)
    checksquare = 0;
}
```

Checking columns is very similar. Finally, the diagonals can be checked in a brute force manner, where we add up all the values one by one.

```c
#include <stdio.h>

#define SIZE 3

int main() {
  int square[SIZE][SIZE], i, j, sum;

// Read in the user's magic square.
printf("Please enter your magic square.\n");
for (i=0; i<SIZE*SIZE; i++)
    scanf("%d", &square[i/SIZE][i%SIZE]);

// Initially, assume it's a magic square
int checksquare = 1;

// Used to see if each number appears exactly once.
int freq[SIZE*SIZE+1];

// Initialize all frequencies to 0.
// Note: We will NOT use index 0.
// in index 1, etc.
for (i=0; i<SIZE*SIZE+1; i++)
    freq[i] = 0;

// Go through each value in the square.
for (i=0; i<SIZE; i++) {
    for (j=0; j<SIZE; j++) {

        // Invalid value – not a magic square.
        if (square[i][j] < 1 || square[i][j] > SIZE*SIZE)
            checksquare = 0;

        // Adjust the appropriate frequency counter.
        freq[square[i][j]]++;
    }
}

// If any number from 1 to 9 doesn't appear once,
// it's not a magic square.
for (i=1; i<SIZE*SIZE+1; i++)
    if (freq[i] != 1)
        checksquare = 0;

// check each row
for (i=0; i<SIZE; i++) {

    // Here we find the sum of the values on row #1.
    sum = 0;
    for (j=0; j<SIZE; j++)
        sum += square[i][j];

    // If this row doesn't pass, not a magic square.
    if (sum != SIZE*(SIZE*SIZE+1)/2)
        checksquare = 0;
}

// Check each column.
for (j=0; j<SIZE; j++) {
    // Here we find the sum of column j.
    sum = 0;
    for (i=0; i<SIZE; i++)
        sum += square[i][j];

    // If this column doesn't pass, not a magic square.
    if (sum != SIZE*(SIZE*SIZE+1)/2)
        checksquare = 0;
}

sum = 0; // Check forward diagonal
for (i=0; i<SIZE; i++)
    sum = sum + square[i][i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;

// Check backward diagonal
sum = 0;
for (i=0; i<SIZE; i++)
    sum = sum + square[i][SIZE-1-i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;

// Output the result.
if (checksquare)
    printf("You have a magic square\n");
else
    printf("Not a magic square\n");

return 0;
}
```

Let's consider tracing through this code for the following array of values:

```
8 1 6
3 5 7
4 9 2
```

The initial double loop structure goes through each item in this square and adds one to the corresponding frequency array for each number. Thus, the equivalent lines of code that get run are:

```
freq[8]++;
freq[1]++;
freq[6]++;
freq[3]++;
freq[5]++;
freq[7]++;
freq[4]++;
freq[9]++;
freq[2]++;
```

Since the freq array starts with all zeros, after these lines of code are run, every element in the array (except index 0) will store a 1.

As we run through the following code:

```
for (i=1; i<SIZE*SIZE+1; i++)
  if (freq[i] != 1)
    checksquare = 0;
```

the if statement will be false each time, because each value freq[i] that gets evaluated will be 1. Thus, the statement checksquare = 0; never triggers.

Now, we get to the following code:

```
for (i=0; i<SIZE; i++) {
  // Here we find the sum of the values on row $i$.
  sum = 0;
  for (j=0; j<SIZE; j++)
    sum += square[i][j];

  // If this row doesn't pass, not a magic square.
  if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;
}
```

When i is 0, we set sum to 0, and then add the following three values into sum: square[0][0], square[0][1], and square[0][2].

These evaluate to 8, 1 and 6, respectively, so sum will equal 15 when the j loop is done.

Then, we will compare this value to the expression SIZE*(SIZE*SIZE+1) / 2, which also evaluates to 15, so if the if statement doesn't trigger.

Next, when i is equal to 1, we will reset sum to 0. Then we will add into sum square[1][0], square[1][1], and square[1][2].

These evaluate to 3, 5 and 7, respectively, so sum will equal 15 when the j loop is done. Once again, the if statement doesn't trigger.

Then we add 4, 9 and 2 to obtain 15 and see that this row is valid as well.

The next set of code:

```
// Check each column.
for (j=0; j<SIZE; j++) {
    // Here we find the sum of column j.
    sum = 0;
    for (i=0; i<SIZE; i++)
        sum += square[i][j];
    // If this column doesn't pass, not a magic square.
    if (sum != SIZE*(SIZE*SIZE+1)/2)
        checksquare = 0;
}
```

will add 8, 3 and 4 to obtain 15. Then it will add 1,5, and 9 to get 15. Finally it will add 6, 7, and 2 to get 15. Each time, sum will equal 15 and the if statement will never trigger.

Next we have:

```
sum = 0; // Check forward diagonal
for (i=0; i<SIZE; i++)
    sum = sum + square[i][i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;
```

This adds square[0][0], square[1][1], and square[2][2], or 8, 5 and 2 to get 15.

Finally, the logic for the backwards diagonal is the most tricky:

```
// check backward diagonal
sum = 0;
for (i=0; i<SIZE; i++)
    sum = sum + square[i][SIZE-1-i];
if (sum != SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;
```

The key here is that when we are on row 0, we need column 2, or more generally, column SIZE-1. When we are on row 1, we need column 1, or more generally column SIZE-2. Following this pattern, we realize that the column should be the row index subtracted from SIZE-1. Thus, this code will add square[0][2], square[1][1] and square[2][0], which are 6, 5, and 4, respectively, to obtain 15. Once again, the if statement doesn't trigger.

Once we have gone through all of these checks, if none of the if statements have triggered, we know that we have a Magic Square and output that. If any of these if statements have triggered, checksquare will be 0 and the corresponding message will get printed at the end.

Notice in the solution that all of the initial work has been generalized to work for potential magic squares of other sizes than 3x3.

Doing this forces the programmer to truly determine many patterns and figure out how to express those patterns in code. In particular, notice the use of the formula for the sum of each row, column and diagonal.

Also notice the tedious nature of this code. For this particular problem it is unavoidable. In fact, in many types of games with two dimensional grids, there is no other solution than doing an exhaustive search, as we have done here. Although this program seems complicated, no individual part of it is terribly complicated. The key to successfully putting a program such as this together is first breaking down the problem into its several different parts and solving each of those parts separately. (This typically seems less daunting than the whole task.) In the development process, only one piece at a time should be written before it is tested. Once the programmer is fairly confident that the tested piece works she should move on to working on the next part.

## 12.2 Practice Programs

Sample solutions to these problems will be included by the beginning of 2013 at the following website:

http://www.cs.ncf.ca/~dmarrero/ucf/transparency/cop3223/book

Note: Most programs with two dimensional arrays tend to involve more complexity than many of the previous examples in this book. Thus, solutions to most of these practice problems are significantly longer than practice programs in previous chapters and are likely to take significantly more time than previous practice problems may have taken. All of the solutions to these programs can be improved once functions (Chapters 13, 14) are incorporated.

- 1) Write a program that allows two users to play tic-tac-toe against each other. Ask the user to enter in their move with integers in between 0 and 2, inclusive, specifying the row and column of the square to place a piece. Assume
