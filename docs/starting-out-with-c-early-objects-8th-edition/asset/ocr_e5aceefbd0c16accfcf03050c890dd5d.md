12.11 Write a statement that will convert the string “7.2389” to a double and store the result in the variable num.
12.12 Write a statement that will convert the integer 127 to a string, stored in base 10 notation in the array value.

# # 12.4 Writing Your Own C-String Handling Functions

**CONCEPT:** You can design your own specialized functions for manipulating strings.

By being able to pass arrays as arguments, you can write your own functions for processing C-strings. For example, Program 12-11 uses a function to copy a C-string from one array to another.

# ## Program 12-11

```
```cpp
// This program uses a function to copy
// a string into an array.
#include <iostream>
using namespace std;
// Function prototype
void stringCopy(char [], const char []);
int main()
{
     // Define two arrays of char
     const int S_LENGTH = 30;
     char dest[S_LENGTH], source[S_LENGTH];
     // Read a string into a source array
     cout << "Enter a string with no more than "
          << S_LENGTH - 1 << " characters:\n";
     cin.getline(source, S_LENGTH);
     // Copy it into a destination array and print
     stringCopy(dest, source);
     cout << "The string you entered is:\n" << dest << endl;
     return 0;
}
//***************************************************************
// Definition of the stringCopy function.                    *
// This function accepts two character arrays as             *
// arguments. The function assumes the two arrays            *
// contain C-strings. The contents of the second             *
// array are copied to the first array.                      *
//***************************************************************
```
```