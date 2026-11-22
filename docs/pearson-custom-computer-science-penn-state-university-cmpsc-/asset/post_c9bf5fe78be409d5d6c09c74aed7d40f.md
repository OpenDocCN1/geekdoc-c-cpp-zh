
Here is the assignment: Write a program that can be used by a small theater to sell tickets for performances. The theater's auditorium has 15 rows of seats, with 30 seats in each row. The program should display the screen that shows which seats are available and which are taken. For example, the following screen shows a chart depicting each seat in the theater. Seats that are taken are represented by an * symbol, and seats that are available are represented by a # symbol.

## Seats

```
123456789012345678901234567890
Row 1 *****#**********#*****#********
Row 2 ****************#**************
Row 3 ****************#**************
Row 4 *****#**********#*****#********
Row 5 ****************#**************
Row 6 ****************#**************
Row 7 ****************#**************
Row 8 ****************#**************
Row 9 ****************#**************
Row 10 ****************#**************
Row 11 ****************#**************
Row 12 ****************#**************
Row 13 ****************#**************
Row 14 ****************#**************
Row 15 ****************#**************
```

Here is a list of tasks this program must perform:

- When the program begins, it should ask the user to enter the seat prices for each row. The prices can be stored in a separate array. (Alternatively, the prices may be read from a file.)
- Once the prices are entered, the program should display a seating chart similar to the one shown above. The user may enter the row and seat numbers for tickets being sold. Every time a ticket or group of tickets is purchased, the program should display the total ticket prices and update the seating chart.
- The program should keep a total of all ticket sales. The user should be given an option of viewing this amount.
- The program should also give the user an option to see a list of how many seats have been sold, how many seats are available in each row, and how many seats are available in the entire auditorium.

Input Validation: When tickets are being sold, do not accept row or seat numbers that do not exist. When someone requests a particular seat, the program should make sure that seat is available before it is sold.

- 1 Focus on Software Engineering: Introduction to Search Algorithms
- 2 Focus on Problem Solving and Program Design: A Case Study
- 3 Focus on Software Engineering: Introduction to Sorting Algorithms
- 4 Focus on Problem Solving and Program Design: A Case Study
- 5 If You Plan to Continue in Computer Science: Sorting and Searching vectors

## Focus on Software Engineering: Introduction to Search Algorithms

CONCEPT: A search algorithm is a method of locating a specific item in a larger collection of data. This section discusses two algorithms for searching the contents of an array.

It's very common for programs not only to store and process data stored in arrays, but to search arrays for specific items. This section will show you two methods of searching an array: the linear search and the binary search. Each has its advantages and disadvantages.

## The Linear Search

The linear search is a very simple algorithm. Sometimes called a sequential search, it uses a loop to sequentially step through an array, starting with the first element. It compares each element with the value being searched for and stops when either the value is found or the end of the array is encountered. If the value being searched for is not in the array, the algorithm will unsuccessfully search to the end of the array.

Here is the pseudocode for a function that performs the linear search:

```
Set found to false.
Set position to -1.
Set index to 0.
While found is false and index < number of elements
    If list[index] is equal to search value
        found = true.
        position = index.
    End If
    Add 1 to index.
End While
Return position.
```

The function searchList shown below is an example of C++ code used to perform a linear search on an integer array. The array list, which has a maximum of numElems elements, is searched for an occurrence of the number stored in value. If the number is found, its array subscript is returned. Otherwise, -1 is returned indicating the value did not appear in the array.

```
int searchList(const int list[], int numElems, int value)
{
    int index = 0;          // Used as a subscript to search array
    int position = -1;      // To record position of search value
    bool found = false;     // Flag to indicate if the value was found

    while (index < numElems && !found)
    {
        if (list[index] == value)     // If the value is found
        {
            found = true;             // Set the flag
            position = index;         // Record the value's subscript
        }
        index++;                      // Go to the next element
    }
    return position;                  // Return the position, or -1
}
```

> > NOTE: The reason -1 is returned when the search value is not found in the array is because -1 is not a valid subscript.

Program 1 is a complete program that uses the searchList function. It searches the five-element array tests to find a score of 100.

## Program 1

```
// This program demonstrates the searchList function, which
// performs a linear search on an integer array.
#include <iostream>
using namespace std;

// Function prototype
int searchList(const int [], int, int);
const int SIZE = 5;

int main()
{
   int tests[SIZE] = {87, 75, 98, 100, 82};
   int results;

// Search the array for 100.
results = searchList(tests, SIZE, 100);

// If searchList returned -1, then 100 was not found.
if (results == -1)
   cout << "You did not earn 100 points on any test\n";
else
{
   // Otherwise results contains the subscript of
   // the first 100 found in the array.
   cout << "You earned 100 points on test ";
   cout << (results + 1) << endl;
}
return 0;
}

//********************************************************************
// The searchList function performs a linear search on an *
// integer array. The array list, which has a maximum of numElems *
// elements, is searched for the number stored in value. If the *
// number is found, its array subscript is returned. Otherwise, *
// -1 is returned indicating the value was not in the array. *
//********************************************************************
int searchList(const int list[], int numElems, int value)
{
   int index = 0; // Used as a subscript to search array
   int position = -1; // To record position of search value
   bool found = false; // Flag to indicate if the value was found
   while (index < numElems && !found)
   {
      if (list[index] == value) // If the value is found
      {
         found = true; // Set the flag
         position = index; // Record the value's subscript
      }
      index++; // Go to the next element
   }
   return position; // Return the position, or -1
}
```

## Program Output

You earned 100 points on test 4

## Inefficiency of the Linear Search

The advantage of the linear search is its simplicity. It is very easy to understand and implement. Furthermore, it doesn't require the data in the array to be stored in any particular order. Its disadvantage, however, is its inefficiency. If the array being searched contains 20,000 elements, the algorithm will have to look at all 20,000 elements in order to find a value stored in the last element (so the algorithm actually reads an element of the array 20,000 times).

In an average case, an item is just as likely to be found near the beginning of the array as near the end. Typically, for an array of N items, the linear search will locate an item in N/2 attempts. If an array has 50,000 elements, the linear search will make a comparison with 25,000 of them in a typical case. This is assuming, of course, that the search item is consistently found in the array. (N/2 is the average number of comparisons. The maximum number of comparisons is always N.)

When the linear search fails to locate an item, it must make a comparison with every element in the array. As the number of failed search attempts increases, so does the average number of comparisons. Obviously, the linear search should not be used on large arrays if the speed is important.

![](img/ea048bc65e8ee21d98a0fbb890f80641_464_0.png)

## The Binary Search

The *binary search* is a clever algorithm that is much more efficient than the linear search. Its only requirement is that the values in the array be sorted in order. Instead of testing the array's first element, this algorithm starts with the element in the middle. If that element happens to contain the desired value, then the search is over. Otherwise, if the value in the middle element is either greater than or less than the value being searched for. If it is greater, then the desired value (if it is in the list) will be found somewhere in the first half of the array. If it is less, then the desired value (again, if it is in the list) will be found somewhere in the last half of the array. In either case, half of the array's elements have been eliminated from further searching.

If the desired value wasn't found in the middle element, the procedure is repeated for the half of the array that potentially contains the value. For instance, if the last half of the array is to be searched, the algorithm immediately tests its middle element. If the desired value isn't found there, the search is narrowed to the quarter of the array that resides before or after that element. This process continues until either the value being searched for is found or there are no more elements to test.

Here is the pseudocode for a function that performs a binary search on an array:

```
Set first index to 0.
Set last index to the last subscript in the array.
Set found to false.
Set position to -1.
While found is not true and first is less than or equal to last
    Set middle to the subscript halfway between array[first]
    and array[last].
    If array[middle] equals the desired value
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
