In C++ 11 you can also use the range-based for loop to accumulate the total, as shown here.

```
for (int val : units)
    total += val;
```

NOTE: Notice that total is initialized to 0. Recall from Chapter 5 that an accumulator variable must be set to 0 before it is used to keep a running total; otherwise the sum will not be correct.

# Finding the Average of the Values in a Numeric Array

The first step in calculating the average of all the values in an array is to sum the values. The second step is to divide the sum by the number of elements in the array. Assume that the following statements appear in a program.

```
const int NUM_SCORES = 5;
double scores[NUM_SCORES] = {90, 88, 91, 82, 95};
```

The following code calculates the average of the values in the scores array and stores the result in the average variable.

```
double total = 0; // Initialize accumulator
double average; // Will hold the average

for (int count = 0; count < NUM_SCORES; count++)
    total += scores[count];
average = total / NUM_SCORES;
```

As in the previous example, in C++ 11 a range-based for loop could be used to accumulate the total, rather than the regular for loop shown. Regardless of which loop you choose, the statement that divides total by NUM_SCORES to find the average should not be inside the loop. This statement should only execute once, after the loop has finished all its iterations.

# Finding the Highest and Lowest Values in a Numeric Array

The algorithms for finding the highest and lowest values in an array are very similar. First, let's look at code for finding the highest value in an array. Assume that the following lines appear in a program.

```
const int SIZE = 10;
int numbers[SIZE] = {15, 6, 3, 11, 22, 4, 0, 1, 9, 12};
```

The code to find the highest value in the array is as follows.

```
int count, highest;

highest = numbers[0];
for (count = 1; count < SIZE; count++)
{
    if (numbers[count] > highest)
        highest = numbers[count];
}
```

First, we copy the value in the first array element to the variable named highest. Then the loop compares all of the remaining array elements, beginning at subscript 1, to the value stored in highest. Each time it finds a value in the array that is greater than highest, it copies it to highest. When the loop has finished, highest will contain the highest value in the array.