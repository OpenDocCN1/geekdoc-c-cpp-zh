```
// Now the memory should be overwritten
printf("After memset: %s\n", sensitive_data);

return 0;
}
```

In this example, `secure_memset` uses a volatile pointer to prevent the compiler from optimizing out the memory overwrite.

# Use Volatile Keyword

The `volatile` keyword in C informs the compiler that a variable's value can be altered in ways not explicitly specified by the program. This can prevent the compiler from optimizing out code that manipulates sensitive data.

Here's a simple example:

C:

```
#include <stdio.h>

int main() {
    volatile char sensitive_data[] = "This is some sensitive data";
    printf("Before modification: %s\n", sensitive_data);

    // Modify the sensitive data
    for (int i = 0; sensitive_data[i] != '\0'; i++) {
        sensitive_data[i] = '*}';
    }

    // Now the sensitive data should be modified
    printf("After modification: %s\n", sensitive_data);

    return 0;
}
```