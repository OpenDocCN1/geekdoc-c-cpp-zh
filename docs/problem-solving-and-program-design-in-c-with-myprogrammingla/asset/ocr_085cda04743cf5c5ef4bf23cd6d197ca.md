# Chapter Review

+   1. Strings in C are arrays of characters ended by the null character `\0`.
+   2. String input is done using `scanf` and `fscanf` with `%s` descriptors for strings separated by whitespace, using `gets` and `fgets` for input of whole lines, and using `getchar` and `getc` for single character input.
+   3. String output is done using `printf` and `fprintf` with `%s` descriptors; `putchar` and `putc` do single-character output.
+   4. The string library provides functions for string assignment and extraction of substrings (`strcpy` and `strncpy`), for string length (`strlen`), for concatenation (`strcat` and `strncat`), and for alphabetic comparison (`strcmp` and `strncmp`).
+   5. The standard I/O library includes functions for string-to-number (`sscanf`) and number-to-string (`sprintf`) conversion.
+   6. String-building functions typically require the calling module to provide space for the new string as an output parameter, and they return the address of this parameter as the function result.
+   7. String manipulation in C requires the programmer to take great care to avoid overflow of string variables and creation of strings not ending in `\0`. For example, any string-building function that takes no parameter placing a size limitation on the string created (`scanf` with `%s`, `gets`, `strcat`, `sprintf` among others) risks overflow of the destination string.
+   8. Multiple orderings of a list of strings can be maintained by storing the strings once and creating arrays of pointers for additional orderings.
+   9. The ctype library provides functions for classification and conversion of single characters.

# NEW C CONSTRUCTS

| Statement | Effect |
| :--- | :--- |
| `char str[100];` | Allocates space for a string of up to 99 characters plus the null character. |
| `char str[11] = " ";` | Allocates space for a string of up to ten characters plus the null and initializes it to all blanks. |
| `char *abbrevs[10];` | Declares an array of ten pointers to character strings. |
| `const char *argl` | Declares a string input parameter. |
| `const char *argl[]` | |
| `char *out` | Declares a string output or input/output parameter. |
| `char out[];` | |