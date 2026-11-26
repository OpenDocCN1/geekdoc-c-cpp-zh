# 13.3.4 Compliant Solution (calloc())

To correct this error, ensure the pointer returned by calloc() is not null:

```
#include <stdlib.h>
#include <string.h>

enum { SIG_DESC_SIZE = 32 };

typedef struct {
    char sig_desc[SIG_DESC_SIZE];
} signal_info;

void func(size_t num_of_records, size_t temp_num,
          const char *tmp2, size_t tmp2_size_bytes) {
    signal_info *start = (signal_info *)calloc(num_of_records,
                                               sizeof(signal_info));
    if (start == NULL) {
        /* Handle allocation error */
    } else if (tmp2 == NULL) {
        /* Handle error */
    } else if (temp_num > num_of_records) {
        /* Handle error */
    } else if (tmp2_size_bytes < SIG_DESC_SIZE) {
        /* Handle error */
    }

    signal_info *point = start + temp_num - 1;
    memcpy(point->sig_desc, tmp2, SIG_DESC_SIZE);
    point->sig_desc[SIG_DESC_SIZE - 1] = '\0';

    /* ... */

    free(start);
}
```

# 13.3.5 Noncompliant Code Example (realloc())

This noncompliant code example calls realloc() to resize the memory referred to by p. However, if realloc() fails, it returns a null pointer and the connection between the original block of memory and p is lost, resulting in a memory leak.

```
#include <stdlib.h>

void *p;

void func(size_t new_size) {
    if (new_size == 0) {
        /* Handle error */
    }

    p = realloc(p, new_size);
    if (p == NULL) {
        /* Handle error */
    }
}
```