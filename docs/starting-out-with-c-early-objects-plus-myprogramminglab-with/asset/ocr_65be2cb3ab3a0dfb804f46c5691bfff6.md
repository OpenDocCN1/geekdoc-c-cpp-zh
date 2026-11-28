A common mistake when using pointers to char as C-strings is using the pointer when it does not point to a properly allocated C-string. For example, the code

```
char *pname;
cout << "Enter your name: ";
cin >> pname;
```

is erroneous because the program tries to read a string into the memory location pointed to by pname, when pname has not been properly initialized.

# 12.2 Library Functions for Working with C-Strings

CONCEPT: The C++ library provides many functions for working with C-Strings.

The C++ library provides many functions that can be used to work with C-strings. There are functions for determining the length of a string, for concatenating two strings, for comparing two strings, and for searching for the occurrence of one string within another. You must include the cstring header file to use these functions.

# The strlen Function

The strlen function is passed a C-string as its argument and returns the length of the string. This is the number of characters up to, but not including, the null terminator. For example, in the code segment

```
char str[] = "Hello";
int length = strlen(str);
```

the variable length will have the number 5 stored in it.

The length of a string should not be confused with the size of the array holding it. Remember, the only information passed to strlen is the beginning of the C-string. It doesn't know where the array ends, so it looks for the null terminator to indicate the end of the string.

# Passing C-String Arguments

Because C-strings are pointers to char, C-string handling functions take parameters that are arrays of char, or equivalently, pointers to char. The C-string can be passed to the function in any one of the three forms that a C-string can take:

+   • A string literal
+   • The name of an array that stores the C-string
+   • A pointer variable holding the address of the C-string

# The strcat Function

Another example of a C-string handling function is strcat. The strcat function takes two strings as parameters and concatenates them, returning a single string that consists of all the characters of the first string followed by the characters of the second string. Here is an example of its use: