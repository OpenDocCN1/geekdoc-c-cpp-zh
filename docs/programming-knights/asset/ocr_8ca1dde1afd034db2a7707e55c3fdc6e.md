```
#include <stdio.h>
#define SIZE 1000
#define MAXVAL 10000
#define NUMTRIALS 1000
int main( ) {
    int i, correct = 0;
    srand(time(0));
    // Run each trial.
    for (i=0; i<NUMTRIALS; i++) {
        // Fill, sort and check.
        int a[SIZE];
        fillRandomArray(a, SIZE, MAXVAL);
        sort(a, SIZE);
        if (isSorted(a, SIZE))
            correct++;
    }
    printf("%d out of %d trials worked.\n", correct, NUMTRIALS);
    return 0;
}
```

Since this code is doing many operations (near half a billion), it takes a few seconds to run. But, after this test, along with the few special tests we mentioned, we can be fairly confident that the sort function works properly.

# Detailed Trace of the Sorting Program

In this section we will present the entirety of our sorting code and perform a detailed trace through, so that an accurate representation of what is going on in the memory of the computer is given. In the trace through, pay careful attention to the names of each variable in each function and the use of pass by reference. To make this example more manageable, the constants of the program will be set to small values and the print function will be used in the beginning.

```
// Arup Guha
// 9/9/2012
// Sorting Program to Illustrate Arrays as Function Parameters
#include <stdio.h>
```