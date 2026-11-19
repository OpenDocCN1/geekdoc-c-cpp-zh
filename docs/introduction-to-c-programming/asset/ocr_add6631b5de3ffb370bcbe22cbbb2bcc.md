This example includes passing arrays to functions. Notice the special notation that is used when passing an array to a function:

```
void printFloatArray (float arrayIn[], int numRows)
```

When passing a one-dimensional array as a parameter to a function, there is no need to indicate the number of elements in the array argument; it does, however, need to be indicated as an array by including the empty square brackets ([]) following the array name (this indicates to the C++ Compiler that you are passing an array). You also have to pass, as a separate argument, the actual size of the array. This is actually a great advantage, as you can use the same function to process several differently sized arrays, which is demonstrated with these calls in `main()`:

```
printFloatArray (F1,10);
printFloatArray (F2,4);
```

When you need to pass a multidimensional array (like a matrix) to a function, you still have to specify how many columns there are in the array, but not the number of rows:

```
void printMatrixVersion1 (int arrayIn[][4], int numRows)
```

This is due to how the array is stored, in that the compiler can still calculate the correct memory address without the number of actual rows being known at compile time.

ArrayEx4.cpp

```
// Array Example 4 - Passing Arrays to Functions

#include <iostream>

void printFloatArray (float arrayIn[], int numRows) {
    int i;

    for (i=0; i < numRows; i++)
        cout << arrayIn[i] << " ";
    cout << endl << endl;
} // printFloatArray

void printMatrixVersion1
    (int arrayIn[][4], int numRows) {
    int i,j;

    for (i=0; i < numRows; i++) {
        for (j=0; j < 4; j++)
            cout << arrayIn[i][j] << " ";
        cout << endl;
    }
cout << endl;
} // printMatrixVersion1
```