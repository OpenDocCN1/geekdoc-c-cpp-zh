```
for (i = 1; i < size; i++) {
    if (array[i] != array[j]) {
        j++;
        array[j] = array[i];
    }
}
return j + 1;
}
```

# Searching for an element in a 2-d sorted array

Given a 2 dimensional array. Each row and column are sorted in ascending order. How would you find an element in it?

The algorithm works as:

+   1. Start with element at last column and first row
+   2. If the element is the value we are looking for, return true.
+   3. If the element is greater than the value we are looking for, go to the element at previous column but same row.
+   4. If the element is less than the value we are looking for, go to the element at next row but same column.
+   5. Return false, if the element is not found after reaching the element of the last row of the first column. Condition row < r && column >= 0 is false.

Running time = O(N).

# Example 5.38

```
int FindElementIn2DArray(int* arr[], int r, int c, int value)
{
    int row = 0;
    int column = c - 1;

    while (row < r && column >= 0) {
        if (arr[row][column] == value)
            return 1;
    }
}
```