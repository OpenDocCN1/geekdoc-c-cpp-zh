# Program 18-9

```
// This program illustrates the use of a stack to
// implement a nonrecursive quicksort.
#include <stack>
#include <iostream>
#include <fstream>
#include <algorithm> // Needed for swap
using namespace std;

// Function prototypes
void qSort(int a [], int size);
void outputArray(const int a [], int size);
int partition(int a [], int, int);

// Range is used to indicate a segment
// of an array that is still to be sorted
class Range
{
   // Make qSort a friend
   friend void qSort(int a[], int);
   int start;
   int end;
public:
   Range(int s, int e)
   {
      start = s;
      end = e;
   }
};

const int MAX = 100;
int main()
{
   ifstream inputFile;
   string filename = "sort.dat" ;
   int array[MAX];
   int size;
   inputFile.open(filename.data());
   if (!inputFile)
   {
      cout << "The file " << filename << " cannot be "
           << "opened .";
      exit(1);
   }

   // Read the file and count the number of items in the
   // file. Take care not to overrun the array
   size = 0;
   while (inputFile >> array[size])
   {
      size ++;
      if (size == MAX)
         break;
   }
}
```