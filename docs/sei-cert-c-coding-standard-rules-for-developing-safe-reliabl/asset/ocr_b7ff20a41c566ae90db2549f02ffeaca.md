| strncat() <sup>3</sup> | wcscat() <sup>2</sup> | snprintf() | vsnprintf() |
| --- | --- | --- | --- |
| swprintf() | vswprintf() | setvbuf() | tmpnam_s() |
| snprintf_s() | sprintf_s() | vsnprintf_s() | vsprintf_s() |
| gets_s() | getenv_s() | wcstomb_s() | mbstowcs_s() <sup>4</sup> |
| wcstombs_s() <sup>4</sup> | memcpy_s() <sup>4</sup> | memmove_s() <sup>4</sup> | strcpy_s() <sup>4</sup> |
| strncat_s() <sup>4</sup> | strtok_s() <sup>3</sup> | strerror_s() | strnlen_s() |
| asctime_s() | ctime_s() | vsnprintf_s() | vswprintf_s() |
| vsnwprintf_s() | vswprintf_s() | wcscpy_s() <sup>4</sup> | wmemcpy_s() <sup>4</sup> |
| wmemmove_s() <sup>4</sup> | wcscat_s() <sup>4</sup> | wcstok_s() <sup>3</sup> | wcslen_s() |
| wctomb_s() | mbsrtowcs_s() <sup>4</sup> | wcrtomb_s() <sup>4</sup> | memset_s() <sup>5</sup> |

For calls that take a pointer and an integer size, the given size should not be greater than the element count of the pointer.

# 7.5.1.1 Noncompliant Code Example (Element Count)

In this noncompliant code example, the incorrect element count is used in a call to `wmemcpy()`. The `sizeof` operator returns the size expressed in bytes, but `wmemcpy()` uses an element count based on `wchar_t *`.

```
```c
#include <string.h>
#include <wchar.h>

static const char str[] = "Hello world";
static const wchar_t w_str[] = L"Hello world";

void func(void) {
  char buffer[32];
  wchar_t w_buffer[32];

  memcpy(buffer, str, sizeof(str)); /* Compliant */
  wmemcpy(w_buffer, w_str, sizeof(w_str)); /* Noncompliant */
}
```
```

# 7.5.1.2 Compliant Solution (Element Count)

When using functions that operate on pointed-to regions, programmers must always express the integer size in terms of the element count expected by the function. For example, `memcpy()` expects the element count expressed in terms of `void *`, but `wmemcpy()` expects the element count expressed in terms of `wchar_t *`. Instead of the `sizeof` operator, functions that return the number of elements in the string are called, which matches the expected element count for the copy

<sup>4</sup> Takes two pointers and two integers; each integer corresponds to the element count of one of the pointers.
<sup>5</sup> Takes a pointer and two size-related integers; the first size-related integer parameter specifies the number of bytes available in the buffer; the second size-related integer parameter specifies the number of bytes to write within the buffer.