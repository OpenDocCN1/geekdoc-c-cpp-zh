the sentinel value is read, the While expression becomes false and the loop exits (without processing the sentinel).

Often the problem dictates the value of the sentinel. For example, if the problem does not allow data values of 0, then the sentinel value should be 0. Sometimes a combination of values is invalid. The combination of February and 31 as a date is such a case. Sometimes a range of values (negative numbers, for example) is the sentinel.

When you process char data one line of input at a time, the newline character ('\n') often serves as the sentinel. Here's a program that reads and prints all of the characters from one line of an input file:

```
```cpp
// EchoLine program
// This program reads and echoes the characters from one line
// of an input file
//////////////////////////////////////////////////
#include <iostream>
#include <fstream> // For file I/O
using namespace std;
int main()
{
   char inChar; // An input character
   ifstream inFile; // Data file
   inFile.open("text.dat"); // Attempt to open input file
   if (!inFile) // Was it opened?
   {
      cout << "Can't open the input file."; // No--print message
      return 1; // Terminate program
   }
   inFile.get(inChar); // Get first character
   while (inChar != '\n')
   {
      cout << inChar; // Echo it
      inFile.get(inChar); // Get next character
   }
   cout << endl;
   return 0;
}
```
```

Notice that for this particular task we use the get function, not the >> operator, to input a character. Recall that the >> operator skips whitespace characters—including blanks and newlines—to find the next data value in the input stream. In this program, we want to input every character, even a blank and especially the newline character.

What if there aren't any invalid data values that you can use as a sentinel? Then you may have to input an extra value in each iteration, a value whose only purpose is to signal the end of the data. For example, the second value on each line of the following data set is used to indicate whether more data is present. When the sentinel value is 0, there is no more data; when it is 1, there is more data.