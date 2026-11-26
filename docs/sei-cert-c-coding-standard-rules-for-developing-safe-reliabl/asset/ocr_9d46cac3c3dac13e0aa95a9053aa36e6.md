# 10.9.3 Noncompliant Code Example (exit())

This code example is noncompliant because the resource allocated by the call to fopen() is not closed before the program terminates. Although exit() closes the file, the program has no way of determining if an error occurs while flushing or closing the file.

```
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *f = fopen(filename, "w");
    if (NULL == f) {
        exit(EXIT_FAILURE);
    }

    /* ... ... */

    exit(EXIT_SUCCESS);
}
```
```

# 10.9.4 Compliant Solution (exit())

In this compliant solution, the program closes f explicitly before calling exit(), allowing any error that occurs when flushing or closing the file to be handled appropriately:

```
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *f = fopen(filename, "w");
    if (NULL == f) {
        /* Handle error */
    }

    /* ... * /
    if (fclose(f) == EOF) {
        /* Handle error */
    }

    exit(EXIT_SUCCESS);
}
```
```

# 10.9.5 Noncompliant Code Example (POSIX)

This code example is noncompliant because the resource allocated by the call to open() is not closed before function func() returns:

```
```c
#include <stdio.h>
#include <fcntl.h>

int func(const char *filename) {
    int fd = open(filename, O_RDONLY, S_IRUSR);
    if (-1 == fd) {
```
```