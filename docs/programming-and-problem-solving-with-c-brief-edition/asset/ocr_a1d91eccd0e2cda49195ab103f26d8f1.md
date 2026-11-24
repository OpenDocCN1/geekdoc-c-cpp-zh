| Function | Description |
| :--- | :--- |
| `size_t strlen(const char *s);` | Computes the length of the string s. |
| `int strcmp(const char *s1, const char *s2);` | Lexicographically compares strings s1 and s2 and returns an integer greater than, equal to, or less than 0. |
| `char *strncat(char *s1, const char *s2, size_t n);` | Appends a copy of n characters from the string s2 to the end of the string s1. The string s1 must be sufficiently long to hold the result. Returns a pointer to the new string. |
| `char *strncpy(char *s1, const char *s2, size_t n);` | Copies n characters from the string s2 to the string s1. Returns a pointer to the new string. |
| `char *strchr(const char *s, int c);` | Locates the first occurrence of the character c in the string s. Returns a pointer to the location of the character in the string. |
| `char *strstr(const char *s1, const char *s2);` | Locates the first occurrence of the string s2 in the string s1 and returns a pointer to the start of that string. |

It is important to note that C-style strings are mutable. For example, assigning a character to any location in the string will overwrite that character with the one that you specify. Likewise, many of the string operations in the table overwrite their arguments. For instance, the `strncpy` function overwrites the string referenced by its first argument s1. In addition, because C-style strings are just pointers, you must be very careful in using functions such as `strncat`. The strncat function requires that its first argument must be sufficiently long to hold the result of appending the second argument. If it is not, it could lead to problems when the program is executing, possibly causing the program to crash. To this end you must program defensively and use these string functions properly. Thus, always make sure you know the length of a string.

# Converting C Strings to C++ Strings

Programming in C++ will eventually lead to using a library that requires C-style strings. We may need to call a function that requires a C-style string argument or a function that returns a C-style string. You will then be required to convert between the C and C++ string abstractions. Converting from C-style strings to C++ strings is easy. The C++ string provides a constructor for creating C++ strings from C strings:

```
```cpp
char *cdog = "dog";
string cppdog(cdog);
```
```

Likewise, we can convert the C++ string into a C-style string by using the c_str() function:

```
```cpp
char *ccat = cppcat.c_str();
```
```

In this case the c_str() operation provided by the C++ string returns a C-style string, which can then be assigned to a variable of type char*.