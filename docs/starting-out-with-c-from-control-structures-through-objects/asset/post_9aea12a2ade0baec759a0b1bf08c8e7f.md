
## Program 10-9

```cpp
// This program uses the return value of strcmp to
// alphabetically sort two strings entered by the user.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   // Two arrays to hold two strings.
   const int NAME_LENGTH = 30;
   char name1[NAME_LENGTH], name2[NAME_LENGTH];

   // Read two strings.
   cout << "Enter a name (last name first): ";
   cin.getline(name1, NAME_LENGTH);
   cout << "Enter another name: ";
   cin.getline(name2, NAME_LENGTH);

   // Print the two strings in alphabetical order.
   cout << "Here are the names sorted alphabetically:\n";
   if (strcmp(name1, name2) < 0)
   {
      cout << name1 << endl << name2 << endl;
   }
   else if (strcmp(name1, name2) > 0)
   {
      cout << name2 << endl << name1 << endl;
   }
   else
      cout << "You entered the same name twice!\n";

   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter a name (last name first): **Smith, Richard [Enter]**
Enter another name: **Jones, John [Enter]**
Here are the names sorted alphabetically:
Jones, John
Smith, Richard

Table 10-3 provides a summary of the C-string handling functions that we have discussed. All of the functions listed require the cstring header file.

## Table 10-3

| Function | Description |
| :--- | :--- |
| strlen | Accepts a C-string or a pointer to a C-string as an argument. Returns the length of the C-string (not including the null terminator.)<br>_Example Usage:_ `len = strlen(name);` |
| strcat | Accepts two C-strings or pointers to two C-strings as arguments. The function appends the contents of the second string to the first C-string. (The first string is altered, the second string is left unchanged.)<br>_Example Usage:_ `strcat(string1, string2);` |
| strcpy | Accepts two C-strings or pointers to two C-strings as arguments. The function copies the second C-string to the first C-string. The second C-string is left unchanged.<br>Example Usage: `strcpy(string1, string2);` |
| strncat | Accepts two C-strings or pointers to two C-strings, and an integer argument. The third argument, an integer, indicates the maximum number of characters to copy from the second C-string to the first C-string.<br>Example Usage: `strncat(string1, string2, n);` |
| strncpy | Accepts two C-strings or pointers to two C-strings, and an integer argument. The third argument, an integer, indicates the maximum number of characters to copy from the second C-string to the first C-string. If it is less than the length of `string2`, the null terminator is not automatically appended to `string1`. If `n` is greater than the length of `string2`, `string1` is padded with `'\0'` characters.<br>Example Usage: `strncpy(string1, string2, n);` |
| strcmp | Accepts two C-strings or pointers to two C-strings arguments. If `string1` and `string2` are the same, this function returns 0. If `string1` is alphabetically greater than `string2`, it returns a negative number. If `string2` is alphabetically less than `string1`, it returns a positive number.<br>Example Usage: `if (strcmp(string1, string2))` |
| strstr | Accepts two C-strings or pointers to two C-strings as arguments. Searches for the first occurrence of `string2` in `string1`. If an occurrence of `string2` is found, the function returns a pointer to it. Otherwise, it returns a NULL pointer (address 0).<br>Example Usage: `cout << strstr(string1, string2);` |

## Checkpoint

10.6 Write a short description of each of the following functions:

- strlen
- strcat
- strcpy
- strncat
- strncpy
- strcmp
- strstr

10.7 What will the following program segment display?

```cpp
char dog[] = "Fido";
cout << strlen(dog) << endl;
```

10.8 What will the following program segment display?

```cpp
char string1[16] = "Have a ";
char string2[9] = "nice day";
strcat(string1, string2);
cout << string1 << endl;
cout << string2 << endl;
```

- 10.9 Write a statement that will copy the string “Beethoven” to the array composer.

- 10.10 When complete, the following program skeleton will search for the string “Windy” in the array place. If place contains “Windy” the program will display the message “Windy found.” Otherwise it will display “Windy not found.”

```cpp
#include <iostream>
// include any other necessary header files
using namespace std;
int main()
{
    char place[] = "The Windy City";
    // Complete the program. It should search the array place
    // for the string "Windy" and display the message "Windy
    // found" if it finds the string. Otherwise, it should
    // display the message "Windy not found."
    return 0;
}
```

## 10.5 C-String/Numeric Conversion Functions

> **CONCEPT:** The C++ library provides functions for converting a C-string representation of a number to a numeric data type and vice versa. These functions require the `cstdlib` header file to be included.

There is a great difference between a number that is stored as a string and one stored as a numeric value. The string “26792” isn’t actually a number, but a series of ASCII codes representing the individual digits of the number. It uses six bytes of memory (including the null terminator). Because it isn’t an actual number, it’s not possible to perform mathematical operations with it, unless it is first converted to a numeric value.

Several functions exist in the C++ library for converting C-string representations of numbers into numeric values, and vice versa. Table 10-4 shows some of these. Note that all of these functions require the `cstdlib` header file.

## Table 10-4

| Function | Description |
| :--- | :--- |
| `atoi` | Accepts a C-string as an argument. The function converts the C-string to an integer and returns that value.<br>*Example Usage:* `num = atoi("4569");` |
| `atol` | Accepts a C-string as an argument. The function converts the C-string to a long integer and returns that value.<br>*Example Usage:* `lnum = atol("500000");` |
| `atof` | Accepts a C-string as an argument. The function converts the C-string to a double and returns that value.<br>*Example Usage:* `fnum = atof("3.14159");` |
| `itoa` | Converts an integer to a C-string.* The first argument, `value`, is the integer. The result will be stored at the location pointed to by the second argument, `string`. The third argument, `base`, is an integer. It specifies the numbering system that the converted integer should be expressed in (8 = octal, 10 = decimal, 16 = hexadecimal, etc.).<br>*Example Usage:* `itoa(value, string, base);` |

*The `itoa` function is not supported by all compilers.

## The atoi Function

The atoi function converts a string to an integer. It accepts a C-string argument and returns the converted integer value. Here is an example of how to use it:

```cpp
int num;
num = atoi("1000");
```

In these statements, atoi converts the string “1000” into the integer 1000. Once the variable num is assigned this value, it can be used in mathematical operations or any task requiring a numeric value.

## The atol Function

The atol function works just like atoi, except the return value is a long integer. Here is an example:

```cpp
long bigNum;
bigNum = atol("500000");
```

## The atof Function

The atof function accepts a C-string argument and converts it to a double. The numeric double value is returned, as shown here:

```cpp
double num;
num = atof("12.67");
```

Although the atof function returns a double, you can still use it to convert a C-string to a float. For example, look at the following code.

```cpp
float x;
x = atof("3.4");
```

The atof function converts the string “3.4” to the double value 3.4. Because 3.4 is within the range of a float, it can be stored in a float variable without the loss of data.

![](img/cb50af9c16179642c9b2f83307a76847_591_0.png)

> NOTE: If a string that cannot be converted to a numeric value is passed to any of these functions, the function’s behavior is undefined by C++. Many compilers, however, will perform the conversion process until an invalid character is encountered. For example, atoi(“123x5”) might return the integer 123. It is possible that these functions will return 0 if they cannot successfully convert their argument.

## The itoa Function

The itoa function is similar to atoi, but it works in reverse. It converts a numeric integer into a string representation of the integer. The itoa function accepts three arguments: the integer value to be converted, a pointer to the location in memory where the string is to be stored, and a number that represents the base of the converted value. Here is an example:

```cpp
const int SIZE = 10;
char numArray[SIZE];
itoa(1200, numArray, SIZE);
cout << numArray << endl;
```
