```
const char* strrchr(const char* s, int c) // see 17.2
char* strrchr(char* s, int c) // see 17.2
size_t strspn(const char* s1, const char* s2);
const char* strstr(const char* s1, const char* s2) // see 17.2
char* strstr(char* s1, const char* s2) // see 17.2
char* strtok(char* s1, const char* s2);
void* memchr(const void* s, int c, size_t n);
char* strerror(int errnum);
size_t strlen(const char* s);
}
```

```
#define NULL see 18.2.3
```

+   1. The contents and meaning of the header <cstring> are the same as the C standard library header <string.h>.
+   2. The functions strerror and strtok are not required to avoid data races (17.5.5.9).
+   3. [Note: The functions strchr, strpbrk, strrchr, strstr, and memchr, have different signatures in this International Standard, but they have the same behavior as in the C standard library (17.2). — end note]

SEE ALSO: ISO C 7.24.

# 21.5.4 Header <cwchar> synopsis [cwchar.syn]

```
namespace std {
using size_t = see 18.2.4;
using mbstate_t = see below;
using wint_t = see below;

struct tm;

int fwprintf(FILE* stream, const wchar_t* format, ...);
int fwscanf(FILE* stream, const wchar_t* format, ...);
int swprintf(wchar_t* s, size_t n, const wchar_t* format, ...);
int swscanf(const wchar_t* s, size_t n, const wchar_t* format, ...);
int vfwprintf(FILE* stream, const wchar_t* format, va_list arg);
int vfwscanf(FILE* stream, const wchar_t* format, va_list arg);
int vswprintf(wchar_t* s, size_t n, const wchar_t* format, va_list arg);
int vswscanf(const wchar_t* s, size_t n, const wchar_t* format, va_list arg);
int wcscoll(const wchar_t* s1, const wchar_t* s2);
int wcsftime(wchar_t* s, size_t maxsize, const wchar_t* format, const struct tm* timeptr);
int wcsncasecmp(const wchar_t* s1, const wchar_t* s2, size_t n);
int wcsncasecmp_l(const wchar_t* s1, const wchar_t* s2, size_t n, locale_t loc);
int wcsncoll(const wchar_t* s1, const wchar_t* s2, size_t n);
int wcscoll_l(const wchar_t* s1, const wchar_t* s2, locale_t loc);
wint_t fgetwc(FILE* stream);
wint_t fputwc(wchar_t c, FILE* stream);
int fputws(const wchar_t* s, FILE* stream);
int fwide(FILE* stream, int mode);
wint_t getwc(FILE* stream);
wint_t getwchar();
wint_t putwc(wchar_t c, FILE* stream);
wint_t putwchar(wchar_t c);
wint_t ungetwc(wint_t c, FILE* stream);
double wcstod(const wchar_t* nptr, wchar_t** endptr);
float wcstof(const wchar_t* nptr, wchar_t** endptr);
long double wcstold(const wchar_t* nptr, wchar_t** endptr);
long int wcstol(const wchar_t* nptr, wchar_t** endptr, int base);
long long int wcstoll(const wchar_t* nptr, wchar_t** endptr, int base);
}
```