| Function | Description |
|---|---|
| size_t strlen(char s[]) | Returns the length of the string, i.e., the number of the characters before the null terminator. |
| strcpy(char s1[], const char s2[]) | Copies string s2 to string s1. |
| strncpy(char s1[], const char s2[], size_t n) | Copies the first n characters from string s2 to string s1. |
| strcat(char s1[], const char s2[]) | Appends string s2 to s1. |
| strncat(char s1[], const char s2[], size_t n) | Appends the first n characters from string s2 to s1. |
| int strcmp(char s1[], const char s2[]) | Returns a value greater than 0, 0, or less than 0 if s1 is greater than, equal to, or less than s2 based on the numeric code of the characters. |
| int strncmp(char s1[], const char s2[], size_t n) | Same as strcmp, but compares up to n number of characters in s1 with those in s2. |
| int atoi(char s[]) | Returns an int value for the string. |
| double atof(char s[]) | Returns a double value for the string. |
| long atol(char s[]) | Returns a long value for the string. |
| void itoa(int value, char s[], int radix) | Obtains an integer value to a string based on specified radix. |

# ## 7.11.3 Copying Strings Using strcpy and strncpy

Function strcpy can be used to copy a source string in the second argument to a target string in the first argument. The target string must have already been allocated sufficient memory for the function to work. A common mistake is to copy a C-string using code like this:

```
```
char city[30] = "Chicago";
city = "New York"; // Copy New York to city. Wrong!
```
```

In order to copy "New York" to city, you have to use

```
```
strcpy(city, "New York");
```
```

The strncpy function works like strcpy, except that it takes a third argument specifying the number of the characters to be copied. For example, the following code copies the first three characters "New" to city.

```
```
char city[9];
strncpy(city, "New York", 3);
```
```

There is a problem with this code. The strncpy function does not append a null terminator to the target if the specified number of characters is less than or equal to the length of the source string. If the specified number of characters is greater than the length of the source string, the source string is copied to the target padded with null terminators all the way up to the end of the target string. Both strcpy and strncpy can potentially override the bounds of an array. To ensure safe copying, check bounds before using these functions.