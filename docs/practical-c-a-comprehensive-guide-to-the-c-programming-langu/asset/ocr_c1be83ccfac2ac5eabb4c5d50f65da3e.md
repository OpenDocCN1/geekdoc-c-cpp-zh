In this program, `fprintf()` writes an error message to `stderr` when trying to divide by zero.

# File Streams in C

Beyond `stdin`, `stdout`, and `stderr`, C allows the definition of other streams. These additional streams are typically associated with files or other input/output devices and need to be explicitly opened and closed within the program using C standard I/O library functions.

The `fopen()` function can be used to open a file for reading, writing, or both. The function returns a `FILE *` pointer, which can be used with other standard I/O functions.

Here's an example where a file is opened, written to, and then closed:

C:

```
#include <stdio.h>
int main() {
    FILE *fp;
    fp = fopen("test.txt", "w");
    if (fp == NULL) {
        printf("Error opening file!\n");
        return 1;
    }
    fprintf(fp, "This is some text.\n");
    fclose(fp);
    return 0;
}
```