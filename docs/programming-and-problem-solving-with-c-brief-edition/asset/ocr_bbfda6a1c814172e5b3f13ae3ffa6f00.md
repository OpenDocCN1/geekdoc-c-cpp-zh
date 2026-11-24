should be written as a value-returning function, where the return value is the number of lines. The change requires the following steps:

+   1. Replace the word void with the word int in the prototype for function LineCount.
+   2. Remove count from the parameter list.
+   3. Make the same changes in the function definition.
+   4. Declare a local variable to keep a count of the number of lines.
+   5. Return the value of the line count variable.
+   6. Remove the declaration of count from the main program.
+   7. Insert the call to LineCount into the output statement.
+   8. Correct the documentation.

Here is this program with LineCount with these steps taken. The changed lines are shaded.

```
// This program reads a file and prints the line number
// and the number of characters for each line
//****************************************************
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

void LetterCount(string line);
// The number of characters in line is printed

int LineCount(istream& file);
// Number of lines in file is returned

int main()
{
   ifstream inFile;
   inFile.open("test.dat");
   cout << "Number of lines: " << LineCount(inFile) << endl;
   return 0;
}

//****************************************************
void LetterCount(string line)
{
   int count = line.length();
   cout << " has " << count << " characters: " << endl;
}
//****************************************************
```