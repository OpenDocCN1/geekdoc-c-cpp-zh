# ## 3.4.7 Noncompliant Code Example (Identifiers with External Linkage)

In addition to symbols defined as functions in each C standard library header, identifiers with external linkage include errno and math_errhandling, among others, regardless of whether any of them are masked by a macro of the same name.

This noncompliant example provides definitions for the C standard library functions malloc() and free (). Although this practice is permitted by many traditional implementations of UNIX (for example, the Dmalloc library), it is undefined behavior according to the C Standard. Even on systems that allow replacing malloc(), doing so without also replacing aligned_alloc(), calloc(), and realloc() is likely to cause problems.

```
#include <stddef.h>

void *malloc(size_t nbytes) {
    void *ptr;
    /* Allocate storage from own pool and set ptr */
    return ptr;
}

void free(void *ptr) {
    /* Return storage to own pool */
}
```

# ## 3.4.8 Compliant Solution (Identifiers with External Linkage)

The compliant, portable solution avoids redefining any C standard library identifiers with external linkage. In addition, it provides definitions for all memory allocation functions:

```
#include <stddef.h>

void *my_malloc(size_t nbytes) {
    void *ptr;
    /* Allocate storage from own pool and set ptr */
    return ptr;
}

void *my_aligned_alloc(size_t alignment, size_t size) {
    void *ptr;
    /* Allocate storage from own pool, align properly, set ptr */
    return ptr;
}

void *my_calloc(size_t nelems, size_t elsize) {
    void *ptr;
    /* Allocate storage from own pool, zero memory, and set ptr */
    return ptr;
}
```