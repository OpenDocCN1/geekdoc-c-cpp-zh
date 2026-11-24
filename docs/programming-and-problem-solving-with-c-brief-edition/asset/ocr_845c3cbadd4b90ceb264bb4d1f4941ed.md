![](bbox=[0.15, 0.06, 0.8, 0.37])

Suppose there are numItems valid data items in the array. Observe that we perform the numItems-1 passes because count runs from 0 through numItems-2. The loop does not need to be executed when count equals numItems-1 because the last value, data[numItems-1], is in its proper place after the preceding components have been sorted.

This sort, known as the straight selection sort, belongs to a class of algorithms called selection sorts. There are many types of sorting algorithms. Selection sorts are characterized by finding the smallest (or largest) value left in the unsorted portion at each iteration and swapping it with the value indexed by the iteration counter. Swapping the contents of two variables requires a temporary variable so that no values are lost (see FIGURE 11.10).

The following program reads in a set of integer grades from a file, sorts them, and prints the values in order. We have changed the generic names used earlier (data and numItems) to context-dependent names (grades and numGrades).

```
// This program reads grades from a file, sorts them,
// and prints them.
// Assumption: There are no more than 30 grades.
//********************************************************************
#include <iostream>       // For cout, endl
#include <fstream>        // For ifstream
using namespace std;

void Sort(int grades[], int numGrades);
// Post: Values in grades have been put into numeric order

int main ()
{
   ifstream inFile;
   inFile.open("Grades.in");
```