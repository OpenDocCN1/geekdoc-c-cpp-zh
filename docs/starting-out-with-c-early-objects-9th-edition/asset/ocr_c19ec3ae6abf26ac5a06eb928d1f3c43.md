```
return 1 + frequency(ch, inputString, position+1);
else
   return frequency(ch, inputString, position+1);
}
```

The function's parameters are

+   - ch: the character to be searched for and counted
+   - inputString: the string to be searched
+   - position: the starting subscript for the search

The first if statement determines whether the base case, that is, the end of the string, has been reached:

```
if (position == inputString.length())
   return 0;
```

If the end of the string has been reached, the function returns 0, indicating there are no more characters to count. Otherwise, the following if statement is executed:

```
if (inputString[position] == ch)
   return 1 + frequency(ch, inputString, position+1);
else
   return frequency(ch, inputString, position+1);
```

If inputString[position] is the search character, the function performs a recursive call. The return statement returns 1 + the number of times the search character appears in the string, starting at position + 1. If inputString[position] is not the search character, a recursive call is made to search the remainder of the string. Program 14-3 demonstrates the program.

# Program 14-3

```
// This program demonstrates a recursive function for
// counting the number of times a character appears
// in a string.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
int frequency(char ch, string inputString, int pos);

int main()
{
   string inputString = "abcdddef";

   cout << "The letter d appears "
        << frequency('d', inputString, 0) << " times.\n";

   return 0;
}
```