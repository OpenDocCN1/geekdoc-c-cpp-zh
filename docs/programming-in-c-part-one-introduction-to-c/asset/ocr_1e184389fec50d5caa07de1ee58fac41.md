```
Error readFile(const char *filename) {
    FILE *file = fopen(filename, "r");
    if (file == NULL) {
        // Return a custom error structure
        return (Error){1, "Error opening file"};
    }

    // File processing logic here

    fclose(file);
    // Return a success code
    return (Error){0, NULL};
}
```

This allows you to include additional information about the error, such as an error message.

In summary, error handling in C involves a combination of error codes, global variables like errno, setjmp/longjmp for more advanced scenarios, and the creation of custom error structures. Choosing the appropriate technique depends on the complexity of your program and the level of detail required in error reporting.