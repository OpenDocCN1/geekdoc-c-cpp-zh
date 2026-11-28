Program 9-2 is a complete program using the binarySearch function. It searches an array of employee ID numbers for a specific value.

# Program 9-2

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