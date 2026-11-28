Once the loop has finished, userName[k] will either contain a space or a null terminator. If it contains a space, the following if statement, whose action is illustrated in Figure 12-4, replaces it with a null terminator:

```
if (userName[k] == ' ')
    userName[k] = '\0';
```

The new null terminator now becomes the end of the string.

![](bbox=[0.1, 0.23, 0.9, 0.38])

![](bbox=[0.1, 0.4, 0.9, 0.55])

# Using Pointers to Pass C-String Arguments

Pointers are extremely useful for writing functions that process C-strings. If the starting address of a string is passed into a pointer parameter variable, it can be assumed that all the characters from that address up to the byte that holds the null terminator are part of the string. (It isn't necessary to know the length of the array that holds the string.)

Program 12-13 demonstrates a function, countChars, that uses a pointer to count the number of times a specific character appears in a C-string.

```
Program 12-13

// This program demonstrates a function, countChars,
// that counts the number of times a specific
// character appears in a string.
#include <iostream>
using namespace std;

// Function prototype
int countChars(const char *, char);
```