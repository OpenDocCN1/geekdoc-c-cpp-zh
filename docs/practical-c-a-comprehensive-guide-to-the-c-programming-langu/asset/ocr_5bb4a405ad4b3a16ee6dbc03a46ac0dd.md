```
// Now the memory should be overwritten
printf("After memset: %s\n", sensitive_data);

return 0;
}
```

In this example, `memset` is used to overwrite the memory that was used to store a sensitive string. After the call to `memset`, the memory is filled with zeros and the sensitive data is no longer in memory.

However, there's a catch: some compilers might optimize out the call to `memset` if they see that the data isn't used afterwards. To prevent this, you can create a secure version of `memset` that the compiler can't optimize out. Here's an example:

C:

```
#include <stdio.h>
#include <string.h>

// A secure version of memset that won't be optimized out
void *secure_memset(void *v, int c, size_t n) {
    volatile char *p = v;
    while (n--) {
        *p++ = c;
    }
    return v;
}

int main() {
    char sensitive_data[] = "This is some sensitive data";
    printf("Before memset: %s\n", sensitive_data);

    // Use secure_memset to overwrite the memory
    secure_memset(sensitive_data, 0, sizeof(sensitive_data));
```