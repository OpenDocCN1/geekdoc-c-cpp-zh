The C Standard, Annex K, also defines `asctime_s()`, which can be used as a secure substitute for `asctime()`.

The `asctime()` function appears in the list of obsolescent functions in MSC24-C. Do not use deprecated or obsolescent functions.

# 15.3.1 Noncompliant Code Example

This noncompliant code example invokes the `asctime()` function with potentially unsanitized data:

```
#include <time.h>

void func(struct tm *time_tm) {
    char *time = asctime(time_tm);
    /* ... */
}
```

# 15.3.2 Compliant Solution (strftime())

The `strftime()` function allows the programmer to specify a more rigorous format and also to specify the maximum size of the resulting time string:

```
#include <time.h>

enum { maxsize = 26 };

void func(struct tm *time) {
    char s[maxsize];

    /* Current representation for locale */
    const char *format = "%c";

    size_t size = strftime(s, maxsize, format, time);
}
```

This call has the same effects as `asctime()` but also ensures that no more than `maxsize` characters are printed, preventing buffer overflow.

# 15.3.3 Compliant Solution (asctime_s())

The C Standard, Annex K, defines the `asctime_s()` function, which serves as a close replacement for the `asctime()` function but requires an additional argument that specifies the maximum size of the resulting time string:

```
#define __STDC_WANT_LIB_EXT1__ 1
#include <time.h>

enum { maxsize = 26 };
```