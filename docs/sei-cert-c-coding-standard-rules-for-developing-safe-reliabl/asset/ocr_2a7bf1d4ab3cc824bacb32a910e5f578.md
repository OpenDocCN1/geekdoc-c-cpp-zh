# 8.3 STR32-C. Do not pass a non-null-terminated character sequence to a library function that expects a string

Many library functions accept a string or wide string argument with the constraint that the string they receive is properly null-terminated. Passing a character sequence or wide character sequence that is not null-terminated to such a function can result in accessing memory that is outside the bounds of the object. Do not pass a character sequence or wide character sequence that is not null-terminated to a library function that expects a string or wide string argument.

# 8.3.1 Noncompliant Code Example

This code example is noncompliant because the character sequence `c_str` will not be null-terminated when passed as an argument to `printf()`. (See STR11-C. Do not specify the bound of a character array initialized with a string literal on how to properly initialize character arrays.)

```
#include <stdio.h>

void func(void) {
    char c_str[3] = "abc";
    printf("%s\n", c_str);
}
```

# 8.3.2 Compliant Solution

This compliant solution does not specify the bound of the character array in the array declaration. If the array bound is omitted, the compiler allocates sufficient storage to store the entire string literal, including the terminating null character.

```
#include <stdio.h>

void func(void) {
    char c_str[] = "abc";
    printf("%s\n", c_str);
}
```

# 8.3.3 Noncompliant Code Example

This code example is noncompliant because the wide character sequence `cur_msg` will not be null-terminated when passed to `wcslen()`. This will occur if `lessen_memory_usage()` is invoked while `cur_msg_size` still has its initial value of 1024.

```
#include <stdio.h>
#include <wchar.h>

wchar_t *cur_msg = NULL;
size_t cur_msg_size = 1024;
size_t cur_msg_len = 0;
```