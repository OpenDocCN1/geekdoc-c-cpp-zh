# 9.4.3 Noncompliant Code Example (realloc())

In this noncompliant example, the pointer parameter to `realloc()`, `buf`, does not refer to dynamically allocated memory:

```
#include <stdio.h>

enum { BUF_SIZE = 256 };

void f(void) {
    char buf[BUF_SIZE];
    char *p = (char *)realloc(buf, 2 * BUF_SIZE);
    if (p == NULL) {
        /* Handle error */
    }
}
```

# 9.4.4 Compliant Solution (realloc())

In this compliant solution, `buf` refers to dynamically allocated memory:

```
#include <stdio.h>

enum { BUF_SIZE = 256 };

void f(void) {
    char *buf = (char *)malloc(BUF_SIZE * sizeof(char));
    char *p = (char *)realloc(buf, 2 * BUF_SIZE);
    if (p == NULL) {
        /* Handle error */
    }
}
```

Note that `realloc()` will behave properly even if `malloc()` failed, because when given a null pointer, `realloc()` behaves like a call to `malloc()`.

# 9.4.5 Risk Assessment

The consequences of this error depend on the implementation, but they range from nothing to arbitrary code execution if that memory is reused by `malloc()`.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| MEM34-C | High | Likely | Medium | P18 | L1 |