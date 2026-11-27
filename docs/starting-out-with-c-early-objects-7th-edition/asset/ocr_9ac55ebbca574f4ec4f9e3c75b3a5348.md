# Program Output with Example Input Shown in Bold

```
Enter your name: George[Enter]
Hello George
```

A common mistake when using pointers to char as C-strings is using the pointer when it does not point to a properly allocated C-string. For example, the code

```
char *name;
cout << "Enter your name: ";
cin >> name;
```

is erroneous because the program tries to read a string into the memory location pointed to by name, when name has not been properly initialized.

# 12.2 Library Functions for Working with C-Strings

CONCEPT: The C++ library provides many functions for working with C-strings.

The C++ library provides many functions that can be used to work with C-strings. There are functions for determining the length of a string, copying one string to another, concatenating two strings, and for searching for the occurrence of one string within another. You must include the cstring header file to use these functions.

# The strlen Function

The strlen function is passed a C-string as its argument, and returns the length of the string. This is the number of characters up to, but not including, the null terminator. For example, in the code segment

```
char str[20] = "Hello";
int len = strlen(str);
```