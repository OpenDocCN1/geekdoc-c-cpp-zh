# Program # 15

```
#include<iostream.h>
#include<math.h>
void main()
{
double x = 2.0, y = 3.0;
cout<<""Power of ""<<x<<"" = ""<<pow(x, y));
}

Following would be the output of this program:
Power of x = 8
```

# double sqrt(double)

This function is used to calculate the square root of a given input value. It takes a double or a long double value as an input and returns the square root of the input value as a double or a long double value.

# STRING.H

This header file contains various types of string functions. The string functions are used to perform different operations on the strings such as to find length of the strings, to compare two strings with each other, to concatenate two strings, to copy a string value to a variable, to reverse a string, and so on. This header file contains various types of functions. Following is the details of some important and most useful functions of this header file:

| strcat | strchr | strrchr | strstr | strcmp |
|---|---|---|---|---|
| strcmpi | stricmp | strcpy | strncpy | streve |
| strwr | strupr | strlen | strlen | strdup |

# strcat Function

This function is used to concatenate two strings with each other. It appends the second string to the end of the first string. Following is general declaration of this function:

```
char *strcat(char *Destination, const char *Source);
```