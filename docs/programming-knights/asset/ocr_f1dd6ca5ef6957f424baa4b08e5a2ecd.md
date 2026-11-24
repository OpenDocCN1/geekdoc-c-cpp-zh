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
  if (freq[i] == 1)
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
  if (sum == SIZE*(SIZE*SIZE+1)/2)
    checksquare = 0;
}
```

When i is 0, we set sum to 0, and then add the following three values into sum: square[0][0], square[0][1], and square[0][2].

These evaluate to 8, 1 and 6, respectively, so sum will equal 15 when the j loop is done.