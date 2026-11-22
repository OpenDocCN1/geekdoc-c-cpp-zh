- `stdout`: This represents the standard output stream, which typically displays on the computer screen. Functions like `printf()`, `putchar()`, `puts()`, and others output data to `stdout`. Here is an example:

# C:

```
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

In this program, `printf()` writes the string "Hello, World!" followed by a newline to the standard output (`stdout`).

- `stderr`: This is the standard error stream, which is the default output for error messages, typically displayed on the computer screen. Here is an example:

# C:

```
#include <stdio.h>

int main() {
    int dividend = 5;
    int divisor = 0;
    if (divisor == 0) {
        fprintf(stderr, "Error: Division by zero is not allowed.\n");
        return 1;
    }
    printf("The result is %d\n", dividend / divisor);
    return 0;
}
```