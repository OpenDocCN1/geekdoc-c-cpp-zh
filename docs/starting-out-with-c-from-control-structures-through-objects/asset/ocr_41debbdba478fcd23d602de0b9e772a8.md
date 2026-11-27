The following loop adds the values of each element in the array to the total variable. When the code is finished, total will contain the sum of the units array's elements.

```
```cpp
int total = 0; // Initialize accumulator
for (int count = 0; count < NUM_UNITS; count++)
    total += units[count];
```
```

> > NOTE: The first statement in the code segment sets total to 0. Recall from Chapter 5 that an accumulator variable must be set to 0 before it is used to keep a running total or the sum will not be correct.

# ## Getting the Average of the Values in a Numeric Array

The first step in calculating the average of all the values in an array is to sum the values. The second step is to divide the sum by the number of elements in the array. Assume that the following statements appear in a program and that values have been stored in the scores array.

```
```cpp
const int NUM_SCORES = 10;
double scores[NUM_SCORES];
```
```

The following code calculates the average of the values in the scores array. When the code completes, the average will be stored in the average variable.

```
```cpp
double total = 0; // Initialize accumulator
double average; // Will hold the average
for (int count = 0; count < NUM_SCORES; count++)
    total += scores[count];
average = total / NUM_SCORES;
```
```

Notice that the last statement, which divides total by numScores, is not inside the loop. This statement should only execute once, after the loop has finished its iterations.

# ## Finding the Highest and Lowest Values in a Numeric Array

The algorithms for finding the highest and lowest values in an array are very similar. First, let's look at code for finding the highest value in an array. Assume that the following code exists in a program, and that values have been stored in the array.

```
```cpp
const int SIZE = 50;
int numbers[SIZE];
```
```

The code to find the highest value in the array is as follows.

```
```cpp
int count;
int highest;

highest = numbers[0];
for (count = 1; count < SIZE; count++)
{
    if (numbers[count] > highest)
        highest = numbers[count];
}
```
```