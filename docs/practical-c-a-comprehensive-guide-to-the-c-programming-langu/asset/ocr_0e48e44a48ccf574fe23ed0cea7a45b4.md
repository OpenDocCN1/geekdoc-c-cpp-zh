# 2.10 ERROR HANDLING IN C

Error handling is a crucial aspect of programming in C. Unlike some higher-level languages, C does not have built-in exception handling. Instead, you must check for errors manually and handle them appropriately. Here are some common techniques for error handling in C:

# Return Values

Many C functions indicate errors through their return values. For example, the `fopen` function returns `NULL` if the file cannot be opened. It's important to always check the return values of functions and handle any errors that are indicated.

C:

```
FILE *file = fopen("file.txt", "r");
if (file == NULL) {
    printf("Error: Unable to open file\n");
    return 1;
}
```

In this example, if `fopen` returns `NULL`, an error message is printed and the program exits with a non-zero status code.

# Errno

The `errno` variable is a global variable that is set by many C library functions when they encounter an error. You can check the value of `errno` after calling a function to see if an error occurred. The `errno.h` header file