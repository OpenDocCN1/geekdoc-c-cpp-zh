```
cur_msg_len = wcslen(cur_msg);
}
}
```

# ## 8.3.5 Noncompliant Code Example (strncpy ())

Although the `strncpy()` function takes a string as input, it does not guarantee that the resulting value is still null-terminated. In the following noncompliant code example, if no null character is contained in the first `n` characters of the `source` array, the result will not be null-terminated. Passing a non-null-terminated character sequence to `strlen()` is undefined behavior.

```
#include <string.h>

enum { STR_SIZE = 32 };

size_t func(const char *source) {
 char c_str[STR_SIZE];
 size_t ret = 0;

 if (source) {
 c_str[sizeof(c_str) - 1] = '\0';
 strncpy(c_str, source, sizeof(c_str));
 ret = strlen(c_str);
 } else {
 /* Handle null pointer */
 }
 return ret;
}
```

# ## 8.3.6 Compliant Solution (Truncation)

This compliant solution is correct if the programmer's intent is to truncate the string:

```
#include <string.h>

enum { STR_SIZE = 32 };

size_t func(const char *source) {
 char c_str[STR_SIZE];
 size_t ret = 0;

 if (source) {
 strncpy(c_str, source, sizeof(c_str) - 1);
 c_str[sizeof(c_str) - 1] = '\0';
 ret = strlen(c_str);
 } else {
 /* Handle null pointer */
 }
}
```