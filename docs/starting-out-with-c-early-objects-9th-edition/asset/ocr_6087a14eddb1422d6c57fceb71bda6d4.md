A C-string defined as an array can be given its value by initializing it with a string literal, by reading characters into it from the keyboard or a file, or by copying characters into the array one character at a time. Here are some examples of initialization:

```
const int SIZE = 20;
char company[SIZE] = "Robotic Systems, inc.";
char corporation[] = "C. K. Graphics";
```

When initializing an array with a string literal in this manner, the size of the array in the array definition is optional. If not specified, the compiler will set the size to one more than the number of characters in the initializing literal string (thus allowing room for the null terminator).

As described in Chapter 3, C-strings defined as arrays can be read and written using the various objects, operators, and member functions of the input and output stream classes. A C-string stored as a programmer-defined array can be processed using standard subscript notation. Program 12-2 is an example. It outputs a string one character at a time, and stops when it finds the null terminator. It uses the getline member function, covered in Chapter 3, to read the string to be output.

# Program 12-2

```
// This program cycles through a character array, displaying
// each element until a null terminator is encountered.
#include <iostream>
using namespace std;

int main()
{
   const int LENGTH = 80; // Maximum length for string
   char line[LENGTH]; // Array of char

   // Read a string into the character array
   cout << "Enter a sentence of no more than "
        << LENGTH - 1 << " characters:\n";
   cin.getline(line, LENGTH);
   cout << "The sentence you entered is:\n";

   // Loop through the array printing each character
   for (int index = 0; line[index] != '\0'; index++)
      cout << line[index];

   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter a sentence of no more than 79 characters:
C++ is challenging but fun![Enter]
The sentence you entered is:
C++ is challenging but fun!