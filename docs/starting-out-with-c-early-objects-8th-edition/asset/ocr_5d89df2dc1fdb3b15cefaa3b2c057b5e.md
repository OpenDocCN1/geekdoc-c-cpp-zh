result in a memory leak. Program 10-18 is an example of a program that follows these rules. Note that the squares class allocates dynamic memory in its constructor and has a delete statement in its destructor. The program is garnished with output statements in strategic places to show when the new and delete operators in constructors and destructors are called.

# Program 10-18

```
// This program illustrates the use of constructors
// and destructors in the allocation and deallocation of memory.
#include <iostream>
#include <string>
using namespace std;

class Squares
{
private:
   int length; // How long is the sequence
   int *sq; // Dynamically allocated array
public:
   // Constructor allocates storage for sequence
   // of squares and creates the sequence
   Squares(int len)
   {
      length = len;
      sq = new int[length];
      for (int k = 0; k < length; k++)
      {
         sq[k] = (k+1)*(k+1);
      }
      // Trace
      cout << "Construct an object of size " << length << endl;
   }
   // Print the sequence
   void print()
   {
      for (int k = 0; k < length; k++)
         cout << sq[k] << " ";
      cout << endl;
   }
   // Destructor deallocates storage
   ~Squares()
   {
      delete [] sq;
      // Trace
      cout << "Destructor for object of size " << length << endl;
   }
};

/**********************************************************************
// Outputs the sequence of squares in a *
// Squares object *
/**********************************************************************/
```