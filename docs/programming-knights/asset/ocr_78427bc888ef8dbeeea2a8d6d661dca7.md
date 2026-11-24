example is change the variable found to be an accumulator variable that adds up how many times the chosen value was seen. Thus, inside the if statement, instead of just setting found to 1, we would want to add one to it, to indicate that we've seen one more copy of the value for which we are searching. We'll also change the name of the variable so that it is meaningful. Here are the relevant changes:

```
int numTimesSeen = 0;

// Assume the length of numbers is SIZE.
for (index=0; index < SIZE; index++) {
    if (numbers[index] == val) {
        numTimesSeen++;
    }
}

printf("%d was in the array %d times\n", val, numTimesSeen);
```

Basically, all we are doing is going through each value in the array as before. Now, whenever we find the value in question, we simply add one (just like adding a tally mark), indicating that we've seen value one more time. When we are done, this accumulator variable, numTimesSeen, will store the number of times val appears in the array numbers. We will use this idea in future examples.

# Array Example: Finding the Maximum Value in an Array

This works nearly identically to finding the maximum value in a list of numbers entered from the user. In this example, we'll simply read these values into the array first from a file and then go through this array, looking for the maximum value. Assume that the file numbers.txt has exactly 100 integers in it, separated by white space.

```
#include <stdio.h>

#define SIZE 100

int main() {
    // Will store the raw data (numbers) here.
    int numbers[SIZE];

    // Open the array.
    FILE *ifp;
    ifp = fopen("numbers.txt","r");

    // Read in all of the data into the array.
    int i;
}
```