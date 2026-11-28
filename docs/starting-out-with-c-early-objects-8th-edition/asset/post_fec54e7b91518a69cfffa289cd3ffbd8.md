
## Program 9-1 (continued)

```
// Function prototype
int searchList(const int [], int, int);

const int SIZE = 5;

int main()
{
    int tests[SIZE] = {87, 75, 98, 100, 82};
    int results;    // Holds the search results

    // Search the array for the value 100
    results = searchList(tests, SIZE, 100);

    // If searchList returned -1, 100 was not found
    if (results == -1)
        cout << "You did not earn 100 points on any test.\n";
    else
    {   // Otherwise results contains the subscript of
        // the first 100 found in the array
        cout << "You earned 100 points on test ";
        cout << (results + 1) << ".\n";
    }
    return 0;
}
/**********************************************************************
 *                         searchList                                 *
 * This function performs a linear search on an integer array.        *
 * The list array, which has size elements, is searched for           *
 * the number stored in value. If the number is found, its array      *
 * subscript is returned. Otherwise, -1 is returned.                  *
 **********************************************************************/
int searchList(const int list[], int size, int value)
{
    int index = 0;       // Used as a subscript to search array
    int position = -1;   // Used to record position of search value
    bool found = false;  // Flag to indicate if the value was found

    while (index < size && !found)
    {
        if (list[index] == value)   // If the value is found
        {
            found = true;           // Set the flag
            position = index;       // Record the value's subscript
        }
        index++;                    // Go to the next element
    }
    return position;                // Return the position, or -1
}
```

## Program Output

You earned 100 points on test 4.

## Inefficiency of the Linear Search

The advantage of the linear search is its simplicity. It is very easy to understand and implement. Furthermore, it doesn't require the data in the array to be stored in any particular order. Its disadvantage, however, is its inefficiency. If the array being searched contained 20,000 elements, the algorithm would have to look at all 20,000 elements in order to find a value stored in the last element or to determine that a desired element was not in the array.

In a typical case, an item is just as likely to be found near the beginning of the array as near the end. On average, for an array of N items, the linear search will locate an item in N/2 attempts. If an array has 20,000 elements, the linear search will make a comparison with 10,000 of them on average. This is assuming, of course, that the search item is consistently found in the array. (N/2 is the average number of comparisons. The maximum number of comparisons is always N.)

When the linear search fails to locate an item, it must make a comparison with every element in the array. As the number of failed search attempts increases, so does the average number of comparisons. When it can be avoided the linear search should not be used on large arrays if speed is important.

## The Binary Search

![](img/34e6087a6b084e502c9233c5b61bc3ee_624_0.png)

The binary search is a clever algorithm that is much more efficient than the linear search. Its only requirement is that the values in the array be in order. Instead of testing the array's first element, this algorithm starts with the element in the middle. If that element happens to contain the desired value, then the search is over. Otherwise, the value in the middle element is either greater than or less than the value being searched for. If it is greater than the desired value then the value (if it is in the list) will be found somewhere in the first half of the array. If it is less than the desired value then the value (again, if it is in the list) will be found somewhere in the last half of the array. In either case, half of the array's elements have been eliminated from further searching.

If the desired value wasn't found in the middle element, the procedure is repeated for the half of the array that potentially contains the value. For instance, if the last half of the array is to be searched, the algorithm immediately tests its middle element. If the desired value isn't found there, the search is narrowed to the quarter of the array that resides before or after that element. This process continues until the value being searched for is either found or there are no more elements to test.

Here is the pseudocode for a function that performs a binary search on an array whose elements are stored in ascending order.

```
Set first to 0
Set last to the last subscript in the array
Set found to false
Set position to -1
While found is not true and first is less than or equal to last
    Set middle to the subscript halfway between first and last
    If array[middle] equals the desired value
        Set found to true
        Set position to middle
    Else If array[middle] is greater than the desired value
        Set last to middle - 1
    Else
        Set first to middle + 1
    End If
End While
Return position
```

This algorithm uses three index variables: first, last, and middle. The first and last variables mark the boundaries of the portion of the array currently being searched. They are initialized with the subscripts of the array's first and last elements. The subscript of the element approximately halfway between first and last is calculated and stored in the middle variable. If there is no precisely central element, the integer division used to calculate middle will select the element immediately preceding the midpoint. If the element in the middle of the array does not contain the search value, the first or last variables are adjusted so that only the top or bottom half of the array is searched during the next iteration. This cuts the portion of the array being searched in half each time the loop fails to locate the search value.

The function binarySearch in the following example C++ code is used to perform a binary search on an integer array. The first parameter, array, which has size elements, is searched for an occurrence of the number stored in value. If the number is found, its array subscript is returned. Otherwise, -1 is returned indicating the value did not appear in the array.

```
int binarySearch(const int array[], int size, int value)
{
   int   first = 0,             // First array element
         last = size - 1,       // Last array element
         middle,                // Midpoint of search
         position = -1;         // Position of search value
   bool found = false;          // Flag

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

Program 9-2 is a complete program using the binarySearch function. It searches an array of employee ID numbers for a specific value.

## Program 9-2

```
// This program performs a binary search on an integer
// array whose elements are in ascending order.
#include <iostream>
using namespace std;

// Function prototype
int binarySearch(const int [], int, int);

const int SIZE = 20;

int main()
{
    // Create an array of ID numbers sorted in ascending order
    int IDnums[SIZE] = {101, 142, 147, 189, 199, 207, 222,
        234, 289, 296, 310, 319, 388, 394,
        417, 429, 447, 521, 536, 600 };

    int empID, // Holds the ID to search for
        results; // Holds the search results

    // Get an employee ID to search for
    cout << "Enter the employee ID you wish to search for: ";
    cin >> empID;

    // Search for the ID
    results = binarySearch(IDnums, SIZE, empID);

    // If binarySearch returned -1, the ID was not found
    if (results == -1)
        cout << "That number does not exist in the array.\n";
    else
    { // Otherwise results contains the subscript of
        // the specified employee ID in the array
        cout << "ID " << empID << " was found in element "
            << results << " of the array.\n";
    }
    return 0;
}
```
