| Function | Use |
| :--- | :--- |
| strlen | Finds length of a string |
| strlwr | Converts a string to lowercase |
| strupr | Converts a string to uppercase |
| strcat | Appends one string at the end of another |
| strncat | Appends first n characters of a string at the end of another |
| strcpy | Copies a string into another |
| strncpy | Copies first n characters of one string into another |
| strcmp | Compares two strings |
| strncmp | Compares first n characters of two strings |
| strcmpi | Compares two strings by ignoring the case |
| stricmp | Compares two strings without regard to case (identical to strcmpi) |
| strnicmp | Compares first n characters of two strings without regard to case |
| strdup | Duplicates a string |
| strchr | Finds first occurrence of a given character in a string |
| strrchr | Finds last occurrence of a given character in a string |
| strstr | Finds first occurrence of a given string in another string |
| strset | Sets all characters of string to a given character |
| strnset | Sets first n characters of a string to a given character |
| strrev | Reverses string |

# Figure 15.2

From the list given in Figure 15.2, we shall discuss functions strlen(), strcpy(), strcat() and strcmp(), since these are very commonly used. This will also illustrate how the library functions in general handle strings. Let us study these functions one-by-one.

# strlen()

This function counts the number of characters present in a string. Its usage is illustrated in the following program:

```
#include <stdio.h>
#include <string.h>
int main( )
{
   char arr[] = "Bamboozled" ;
   int len1, len2 ;
```