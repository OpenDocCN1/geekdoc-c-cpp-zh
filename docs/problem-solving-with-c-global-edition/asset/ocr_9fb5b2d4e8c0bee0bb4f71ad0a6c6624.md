returned. If found, create a new dynamic array one element smaller than dynamicArray. Copy all elements except entryToDelete into the new array, delete dynamicArray, decrement size, and return the new dynamic array.

Test your functions by adding and deleting several names to the array while outputting the contents of the array. You will have to assign the array returned by addEntry or deleteEntry back to the dynamic array variable in your main function.

+   7. What if C++ had no built-in facility for two-dimensional arrays? It is possible to emulate them yourself with wrapper functions around a one-dimensional array. The basic idea is shown below. Consider the following two-dimensional array:

```
int matrix[2][3];
```

It can be visualized as a table:

| matrix[0][0] | matrix[0][1] | matrix[0][2] |
|---|---|---|
| matrix[1][0] | matrix[1][1] | matrix[1][2] |

The two-dimensional array can be mapped to storage in a one-dimensional array where each row is stored in consecutive memory locations (your compiler actually does something very similar to map two-dimensional arrays to memory).

```
int matrixID[6];
```

| matrix[0][0]|0 | matrixID[0][1]|1 | matrixID[0][2]|2 | matrixID[1][0]|0 | matrixID[1][1]|1 | matrixID[1][2]|2 |

Here, the mapping is as follows:

```
matrix[0][0] would be stored in matrixID[0]
matrix[0][1] would be stored in matrixID[1]
matrix[0][2] would be stored in matrixID[2]
matrix[1][0] would be stored in matrixID[3]
matrix[1][1] would be stored in matrixID[4]
matrix[1][2] would be stored in matrixID[5]
```

Based on this idea, complete the definitions for the following functions:

```
int* create2DArray(int rows, int columns);
```

This creates a one-dimensional dynamic array to emulate a two-dimensional array and returns a pointer to the one-dimensional dynamic array.