Here is the pseudocode for a function that performs the linear search:

```
Set found to false
Set position to -1
Set index to 0
While index < number of elements and found is false
  If list[index] is equal to search value
    found = true
    position = index
  End If
  Add 1 to index
End While
Return position
```

The function searchList, which follows, is an example of C++ code used to perform a linear search on an integer array. The array list, which has a maximum of size elements, is searched for an occurrence of the number stored in value. If the number is found, its array subscript is returned. Otherwise, -1 is returned, indicating the value did not appear in the array.

```
int searchList(const int list[], int size, int value)
{
  int index = 0;       // Used as a subscript to search array
  int position = -1;   // Used to record position of search value
  bool found = false;  // Flag to indicate if the value was found

  while (index < size && !found)
  {
    if (list[index] == value)   // If the value is found
    {
      found = true;             // Set the flag
      position = index;         // Record the value's subscript
    }
    index++;                    // Go to the next element
  }
  return position;              // Return the position, or -1
}
```

> NOTE: The reason -1 is chosen to indicate that the search value was not found in the array is that -1 is not a valid subscript. Any other nonvalid subscript value could also have been used to signal this.

Program 9-1 is a complete program that uses the searchList function. It searches the five-element tests array to find a score of 100.

# Program 9-1

```
// This program demonstrates the searchList function,
// which performs a linear search on an integer array.
#include <iostream>
using namespace std;
```