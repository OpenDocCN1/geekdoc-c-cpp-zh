# The strstr Function

The last function in Table 12-1 is strstr, which searches for a string inside of a string. For instance, it could be used to search for the string “seven” inside the larger string “Four score and seven years ago.” The function’s first argument is the string to be searched, and the second argument is the string to look for. If the function finds the second string inside the first, it returns the address of the occurrence of the second string within the first string. Otherwise it returns the address 0, or the NULL address. Here is an example:

```
char array[] = "Four score and seven years ago";
char *strPtr;
cout << array << endl;
strPtr = strstr(array, "seven"); // search for "seven"
cout << strPtr << endl;
```

In the preceding program segment strstr will locate the string “seven” inside the string “Four score and seven years ago.” It will return the address of the first character in “seven”, which will be stored in the pointer variable strPtr. If run as part of a complete program, the segment will display the following:

```
Four score and seven years ago
seven years ago
```

The strstr function can be useful in any program that must locate information inside one or more strings. Program 12-8, for example, stores a database of product numbers and descriptions in an array of C-strings. It allows the user to look up a product description by entering all or part of its product number.

# Program 12-8

```
// This program uses the strstr function to search an array
// of strings for a name.
#include <iostream>
#include <cstring> // For strstr
using namespace std;

int main()
{
   const int   N_ITEMS = 5,      // Maximum number of items
               S_LENGTH = 31;    // maximum length of description

   // Array of product descriptions
   char prods[N_ITEMS][S_LENGTH] = {"TV327  31 inch Television",
                                    "CD257  CD Player",
                                    "TA677  Answering Machine",
                                    "CS109  Car Stereo",
                                    "PC955  Personal Computer"};
```

(program continues)