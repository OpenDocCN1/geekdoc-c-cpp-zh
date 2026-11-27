```
Set found to true.
Set position to middle.
Else If array[middle] is greater than the desired value
    Set last to middle - 1.
Else
    Set first to middle + 1.
End If.
End While.
Return position.
```

This algorithm uses three index variables: first, last, and middle. The first and last variables mark the boundaries of the portion of the array currently being searched. They are initialized with the subscripts of the array's first and last elements. The subscript of the element halfway between first and last is calculated and stored in the middle variable. If the element in the middle of the array does not contain the search value, the first or last variables are adjusted so that only the top or bottom half of the array is searched during the next iteration. This cuts the portion of the array being searched in half each time the loop fails to locate the search value.

The function binarySearch shown in the following example is used to perform a binary search on an integer array. The first parameter, array, which has a maximum of numElems elements, is searched for an occurrence of the number stored in value. If the number is found, its array subscript is returned. Otherwise, -1 is returned indicating the value did not appear in the array.

```
int binarySearch(int array[], int numElems, int value)
{
    int first = 0,          // First array element
        last = numElems - 1,  // Last array element
        middle,             // Midpoint of search
        position = -1;      // Position of search value
    bool found = false;     // Flag

    while (!found && first <= last)
    {
        middle = (first + last) / 2;   // Calculate midpoint
        if (array[middle] == value)    // If value is found at mid
        {
            found = true;
            position = middle;
        }
        else if (array[middle] > value) // If value is in lower half
            last = middle - 1;
        else                           // If value is in upper half
            first = middle + 1;
    }
    return position;
}
```

Program 8-2 is a complete program using the binarySearch function. It searches an array of employee ID numbers for a specific value.