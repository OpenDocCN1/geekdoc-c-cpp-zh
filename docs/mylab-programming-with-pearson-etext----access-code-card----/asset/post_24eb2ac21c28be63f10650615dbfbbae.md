
```cpp
// Fig 20.3: BinarySearch.cpp
// Binary search of an array.
#include <algorithm>
#include <array>
#include <ctime>
#include <iostream>
#include <random>
using namespace std;

// display array elements from index low through index high
template < typename T, size_t size >
void displayElements( const array< T, size > &items,
   size_t low, size_t high )
{
   for ( size_t i = 0; i < items.size() && i < low; ++i )
      cout << ""; // display spaces for alignment

   for ( size_t i = low; i < items.size() && i <= high; ++i )
      cout << items[ i ] << " "; // display element

   cout << endl;
} // end function displayElements

// perform a binary search on the data
template < typename T, size_t size >
int binarySearch( const array< T, size > &items, const T& key )
{
   int low = 0; // low index of elements to search
   int high = items.size() - 1; // high index of elements to search
   int middle = ( low + high + 1 ) / 2; // middle element
   int location = -1; // key's index; -1 if not found

   do // loop to search for element
   {
      // display remaining elements of array to be searched
      displayElements( items, low, high );

      // output spaces for alignment
      for ( int i = 0; i < middle; ++i )
         cout << " ";

      cout << " * " << endl; // indicate current middle

      // if the element is found at the middle
      if ( key == items[ middle ] ) // location is the current middle
         location = middle; // location
      else if ( key < items[ middle ] ) // middle is too high
         high = middle - 1; // eliminate the higher half
      else // middle is too low
         low = middle + 1; // eliminate the lower half

      middle = ( low + high + 1 ) / 2; // recalculate the middle
   } while ( low <= high && ( location == -1 ) );

   return location; // return location of key
} // end function binarySearch

int main()
{
   // use the default random-number generation engine to produce
   // uniformly distributed pseudorandom int values from 10 to 99
   default_random_engine engine(
      static_cast<unsigned int>(time(nullptr)));
   uniform_int_distribution<unsigned int> randomInt(10, 99);
   const size_t arraySize = 15; // size of array
   array< int, arraySize > arrayToSearch; // create array

   // fill arrayToSearch with random values
   for ( int &item : arrayToSearch )
      item = randomInt( engine );

   sort( arrayToSearch.begin(), arrayToSearch.end() ); // sort the array

   // display arrayToSearch's values
   displayElements( arrayToSearch, 0, arrayToSearch.size() - 1 );

   // get input from user
   cout << "\nPlease enter an integer value (-1 to quit): ";
   int searchKey; // value to locate
   cin >> searchKey; // read an int from user
   cout << endl;

   // repeatedly input an integer; -1 terminates the program
   while ( searchKey != -1 )
   {
      // use binary search to try to find integer
      int position = binarySearch( arrayToSearch, searchKey );
      // return value of -1 indicates integer was not found
      if ( position == -1 )
         cout << "The integer " << searchKey << " was not found.\n";
      else
         cout << "The integer " << searchKey
         << " was found in position " << position << ".\n";

      // get input from user
      cout << "\n\nPlease enter an integer value (-1 to quit): ";
      cin >> searchKey; // read an int from user
      cout << endl;
   } // end while
} // end main
```

```
10 23 27 48 52 55 58 60 62 63 68 72 75 92 97
Please enter an integer value (-1 to quit): 48
10 23 27 48 52 55 58 60 62 63 68 72 75 92 97
                    *
10 23 27 48 52 55 58
        *
The integer 48 was found in position 3.

Please enter an integer value (-1 to quit): 92
10 23 27 48 52 55 58 60 62 63 68 72 75 92 97
        *
62 63 68 72 75 92 97
        *
75 92 97
    *
The integer 92 was found in position 13.

Please enter an integer value (-1 to quit): 22
10 23 27 48 52 55 58 60 62 63 68 72 75 92 97
        *
10 23 27 48 52 55 58
    *
10 23 27
        *
10
    *
The integer 22 was not found.

Please enter an integer value (-1 to quit): -1
```

### Fig. 20.3 | Binary search of an array. (Part 3 of 3.)

### Function Template binarySearch

Lines 25–56 define function template binarySearch, which has two parameters—a reference to the array to search and a reference to the search key. Lines 28–30 calculate the low end index, high end index and middle index of the portion of the array that the algorithm is currently searching. When binarySearch is first called, low is 0, high is the array’s size minus 1 and middle is the average of these two values. Line 31 initializes location to −1—the value that binarySearch returns if the search key is not found. Lines 33–53 loop until low is greater than high (indicating that the element was not found) or location does not equal −1 (indicating that the search key was found). Line 45 tests whether the value in the middle element is equal to key. If so, line 46 assigns the middle index to location. Then the loop terminates and location is returned to the caller. Each iteration of the loop that does not find the search key tests a single value (line 45) and eliminates half of the remaining values in the array (line 48 or 50).

### Function main

Lines 62–64 set up a random-number generator for int values from 10–99. Lines 66–71 create an array and fill it with random ints. Recall that the binary search algorithm requires a sorted array, so line 73 calls the Standard Library function sort to sort arrayToSearch’s elements into ascending order. Line 76 displays arrayToSearch’s sorted contents.

Lines 85–101 loop until the user enters the value –1. For each search key the user enters, the program performs a binary search of arrayToSearch to determine whether it contains the search key. The first line of output from this program shows arrayToSearch’s contents in ascending order. When the user instructs the program to search for 48, the program first tests the middle element, which is 60 (as indicated by *). The search key is less than 60, so the program eliminates the second half of the array and tests the middle element from the first half of the array. The search key equals 48, so the program returns the index 3 after performing just two comparisons. The output also shows the results of searching for the values 92 and 22.

### Efficiency of Binary Search

In the worst-case scenario, searching a sorted array of 1023 elements will take only 10 comparisons when using a binary search. Repeatedly dividing 1023 by 2 (because, after each comparison, we can eliminate from consideration half of the remaining elements) and rounding down (because we also remove the middle element) yields the values 511, 255, 127, 63, 31, 15, 7, 3, 1 and 0. The number 1023 (2^10 - 1) is divided by 2 only 10 times to get the value 0, which indicates that there are no more elements to test. Dividing by 2 is equivalent to one comparison in the binary search algorithm. Thus, an array of 1,048,575 (2^20 - 1) elements takes a maximum of 20 comparisons to find the key, and an array of approximately one billion elements takes a maximum of 30 comparisons to find the key. This is a tremendous performance improvement over the linear search. For a one-billion-element array, this is a difference between an average of 500 million comparisons for the linear search and a maximum of only 30 comparisons for the binary search! The maximum number of comparisons needed for the binary search of any sorted array is the exponent of the first power of 2 greater than the number of elements in the array, which is represented as log2 n. All logarithms grow at roughly the same rate, so in Big O notation the base can be omitted. This results in a Big O of O(log n) for a binary search, which is also known as logarithmic runtime and pronounced “on the order of log n” or more simply “order log n.”

## 20.3 Sorting Algorithms

Sorting data (i.e., placing the data into some particular order, such as ascending or descending) is one of the most important computing applications. A bank sorts all of its checks by account number so that it can prepare individual bank statements at the end of each month. Telephone companies sort their lists of accounts by last name and, further, by first name to make it easy to find phone numbers. Virtually every organization must sort some data, and often, massive amounts of it. Sorting data is an intriguing, computer-intensive problem that has attracted intense research efforts.

An important point to understand about sorting is that the end result—the sorted array—will be the same no matter which algorithm you use to sort the array. Your algorithm choice
