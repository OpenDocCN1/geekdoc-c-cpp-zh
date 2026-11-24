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