> NOTE: When using a printable character such as $ to delimit information in a file, be sure to select a character that will not actually appear in the information itself. Since it's doubtful that anyone's name or address contains a $ character, it's an acceptable delimiter. If the file contained dollar amounts, however, another delimiter would have been chosen.

# The get Family of Member Functions

Each of the input classes ifstream , fstream , and istringstream has a family of get member functions that can be used to read single characters:

```
int get();
istream& get(char& c);
```

The first version reads a single character. If successful, returns an integer code representing the character that was read. If unsuccessful, it sets the error codes on the stream and returns the special value EOF. The following program uses the get function to copy a file to the screen. The loop of lines 27–32 terminates when get() returns EOF.

![](bbox=[0.07, 0.25, 0.14, 0.35])

# Program 13-8

```
// This program demonstrates the use of the get member
// functions of the istream class
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
   // Variables needed to read file one character at a time
   string fileName;
   fstream file;
   char ch;   // character read from the file

   // Get file name and open file
   cout << "Enter a file name: ";
   cin >> fileName;

   file.open(fileName.c_str(), ios::in);
   if (!file)
   {
      cout << fileName << " could not be opened.\n";
      return 1;
   }
```