![](bbox=[0.25, 0.06, 0.7, 0.38])

in the collating sequence. Likewise, if we subtract 'a' from any lowercase letter, we get its position in the collating sequence. That is,

```
'A' - 'A' = 0
'B' - 'B' = 1
.
.
.
'a' - 'a' = 0
'b' - 'b' = 1
.
.
.
```

We can read a character and, if it is a letter, convert it to uppercase and use the result of subtracting 'A' from it as an index into the array of counters. See FIGURE 11.7.

Here is the program that uses the array to count the letters in text. The output is based on the same data that were used to test the Rich Uncle program in Chapter 7.

```
// ********** program counts and prints the frequency *********
// This program counts and prints the frequency of
// occurrence of alphabetic characters in a file
// ************************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
#include <cctype>
using namespace std;
int main ()
{
// Declarations
int counters[26];
ifstream infile;
infile.open("text.dat");
```