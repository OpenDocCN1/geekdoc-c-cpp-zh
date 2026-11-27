stops when either the value is found or the end of the array is encountered. If the value being searched for is not in the array, the algorithm will search to the end of the array.

# Here is the pseudocode for a function that performs the linear search:

```
Set found to false
Set position to -1
Set index to 0
While index < number of elements and found is false
    If list[index] is equal to search value
        Set found to true
        Set position to index
    End If
    Add 1 to index
End While
Return position
```

The function accepts, which follows, is an example C++ code used to perform a linear search of an integer array. The array list, which has an on an array elements, is searched for an occurrence of the number stored in value. If the number is found, its array subscript is returned. Otherwise, -1 is returned, indicating the value did not appear in the array.

```
int searchList(int list[], int numElems, int value)
{
   int index = 0; // Used as a subscript to
   int position = -1; // Used to record position
   bool found = false; // Flag to indicate if the
   // value was found
   while (index < numElems && !found)
   {
      if (list[index] == value) // If the value
      {
         found = true; // Set the flag
         position = index; // Record the
         // value's subscript
      }
      index++; // Go to the
      // next element
   }
   return position; // Return the
   // position, or -1
}
```