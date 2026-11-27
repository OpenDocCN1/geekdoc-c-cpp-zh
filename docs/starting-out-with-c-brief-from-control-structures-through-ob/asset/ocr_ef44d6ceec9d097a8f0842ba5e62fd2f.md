# 12.5 Member Functions for Reading and Writing Files

CONCEPT: File stream objects have member functions for more specialized file reading and writing.

If whitespace characters are part of the data in a file, a problem arises when the file is read by the >> operator. Because the operator considers whitespace characters as delimiters, it does not read them. For example, consider the file murphy.txt, which contains the following data:

```
Jayne Murphy
47 Jones Circle
Almond, NC 28702
```

Figure 12-5 shows the way the data is recorded in the file.

# Figure 12-5

| J | a | y | n | e |   | M | u | r | p | h | y | \n | 4 | 7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|   | J | o | n | e | s |   | C | i | r | c | l | e | \n | A |
| I | m | o | n | d | , |   | N | C |   |   | 2 | 8 | 7 | 0 |
| 2 | \n | <EOF> |   |   |   |   |   |   |   |   |   |   |   |   |   |

The problem that arises from the use of the >> operator is evident in the output of Program 12-7.

# Program 12-7

```
// This program demonstrates how the >> operator should not
// be used to read data that contain whitespace characters
// from a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   const int SIZE = 81; // Size of input array
   char input[SIZE]; // To hold file input
   fstream nameFile; // File stream object
```