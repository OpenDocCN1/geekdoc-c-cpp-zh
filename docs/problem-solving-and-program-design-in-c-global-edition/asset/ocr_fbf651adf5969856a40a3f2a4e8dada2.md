| Syntax | Header File | Purpose |
| :--- | :--- | :--- |
| `ldiv_t ldiv(long int numer, long int denom);` | `stdlib.h` | Divides two `long int`s, returning quotient and remainder in a structure whose components are `quot` and `rem`. |
| `struct lconv *localeconv(void);` | `locale.h` | Sets up country-specific monetary and other numeric formats. |
| `struct tm *localtime(const time_t *timer);` | `time.h` | Accepts the address of a value returned by `time` and returns a pointer to a structure of type `tm` in which the time is corrected for the time zone and possible daylight savings time. |
| `double log(double x);` | `math.h` | Calculates the natural logarithm of `x`. |
| `double log10(double x);` | `math.h` | Calculates `log10(x)`. |
| `void longjmp(jmp_buf jmpbuf, int retval);` | `setjmp.h` | Restores the task state captured by the last call to `setjmp` with the argument `jmpbuf`; then returns in such a way that `setjmp` appears to have returned with the value `retval`. |
| `void *malloc(size_t size);` | `stdlib.h` | Allocates a block of `size` bytes from the memory heap and returns a pointer to the newly allocated block. |
| `int mblen(const char *s, size_t n);` | `stdlib.h` | Returns the size in bytes of the multibyte character pointed to by `s` (`n` is the maximum size of the character). |
| `size_t mbstowcs(wchar_t *pwcs, const char *s, size_t n);` | `stdlib.h` | Converts up to `n` multibyte characters from string `s` to wide characters stored in array `pwcs`. |
| `int mbtowc(wchar_t *pwc, const char *s, size_t n);` | `stdlib.h` | Converts the multibyte character accessed by `s` to a wide character. |
| `void *memchr(const void *s, int c, size_t n);` | `string.h` | Searches the first `n` bytes of the block pointed to by `s` for first occurrence of character `c`. |
| `int memcmp(const void *s1, const void *s2, size_t n);` | `string.h` | Compares two blocks for a length of exactly `n` bytes; return value < 0 means `s1` less than `s2`, value = 0 means same as, and value > 0 means greater than. |
| `void *memcpy(void *dest, const void *src, size_t n);` | `string.h` | Copies a block of `n` bytes from `src` to `dest` (behavior undefined if `src` and `dest` overlap); returns `dest`. |
| `void *memmove(void *dest, const void *src, size_t n);` | `string.h` | Copies a block of `n` bytes from `src` to `dest` (copy is correct even if `src` and `dest` overlap); returns `dest`. |
| `void *memset(void *s, int c, size_t n);` | `string.h` | Sets the first `n` bytes of the array `s` to the character `c`. |