then closed and reopened for input. The integer is read from the file, and then a second read operation is performed. Since there is only one item in the file, the second read operation will result in an error.

# Program 13-9

```
// This program demonstrates the return value of
// the stream objects' error testing member functions.
#include <iostream>
#include <fstream>
using namespace std;

// Function prototype
void showState(fstream &);

int main()
{
   // Open a file, write a number to it, and show file status.
   fstream testFile("stuff.dat", ios::out);

   // Write a number to the file.
   testFile << 10;

   // Show the effect of writing to the file.
   showState(testFile);

   // Close the file.
   testFile.close();

   // Open the same file, read the number, show status,
   // then attempt to read another item from the file.
   testFile.open("stuff.dat", ios::in);

   // Show the effect of reading from the file.
   showState(testFile);

   cout << "Cannot open the file.\n";
   return 0;
}
```