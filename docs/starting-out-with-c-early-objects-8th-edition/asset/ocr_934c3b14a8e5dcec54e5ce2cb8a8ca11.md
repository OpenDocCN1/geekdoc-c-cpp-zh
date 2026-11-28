```
// Determine whether the elements contain the same data
while (arraysEqual && count < SIZE)
{
    if (arrayA[count] != arrayB[count])
        arraysEqual = false;
    count++;
}
// Display the appropriate message
if (arraysEqual)
    cout << "The arrays are equal.\n";
else
    cout << "The arrays are not equal.\n";
```

This code determines whether arrayA and arrayB contain the same values. A bool variable arraysEqual, which is initialized to true, signals whether or not the arrays are equal. Another variable count, which is initialized to 0, is used as a loop counter.

Then a while loop begins. The loop executes as long as arraysEqual is true and the counter variable count is less than SIZE. During each iteration, it compares a different pair of corresponding elements in the arrays. If it finds two corresponding elements that have different values, the arraysEqual variable is set to false, which allows the loop to be exited without examining any more values. After the loop finishes, an if statement tests the arraysEqual variable. If the variable is still true, then no differences were found. The arrays are equal, and a message indicating this is displayed. Otherwise, they are not equal, so a different message is displayed. This code can be found in the program ArrayCompare.cpp in the Chapter 8 folder on the book’s companion website.

# Summing the Values in a Numeric Array

To sum the values in an array, you must use a loop with an accumulator variable. The loop adds the value in each array element to the accumulator. For example, assume that the following statements appear in a program.

```
const int NUM_UNITS = 6;
int units[NUM_UNITS] = {16, 20, 14, 8, 6, 10};
int total = 0;          // Initialize accumulator
```

The following loop adds the values of each element in the array to the total variable. When the code is finished, total will contain the sum of the units array’s elements.

```
for (int count = 0; count < NUM_UNITS; count++)
    total += units[count];
```

NOTE: Notice that total is initialized to 0. Recall from Chapter 5 that an accumulator variable must be set to 0 before it is used to keep a running total or the sum will not be correct.

# Finding the Average of the Values in a Numeric Array

The first step in calculating the average of all the values in an array is to sum the values. The second step is to divide the sum by the number of elements in the array. Assume that the following statements appear in a program.

```
const int NUM_SCORES = 5;
double scores[NUM_SCORES] = {90, 88, 91, 82, 95};
```