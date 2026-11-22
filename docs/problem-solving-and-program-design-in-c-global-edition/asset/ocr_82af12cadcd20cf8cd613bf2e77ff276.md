# LIBRARY FACILITIES ALPHABETIZED BY NAME (continued)

| Syntax | Header File | Purpose |
|---|---|---|
| `size_t strftime(char *s, size_t maxsize, const char *fmt, const struct tm *t);` | `time.h` | Formats time for output according to the fmt specifications; returns the number of characters placed into s. |
| `size_t strlen(const char *s);` | `string.h` | Returns the number of characters in s, not counting the null terminating character. |
| `char *strncat(char *dest, const char *src, size_t maxlen);` | `string.h` | Copies at most maxlen characters of src to the end of dest and appends a null character. |
| `int strncmp(const char *s1, const char *s2, size_t maxlen);` | `string.h` | Compares a portion (no more than maxlen characters) of one string to a portion of another; return value < 0 means portion of s1 less than portion of s2, value = 0 means same as, and value > 0 means greater than. |
| `char *strncpy(char *dest, const char *src, size_t maxlen);` | `string.h` | Copies up to maxlen characters from src into dest, truncating or null-padding dest (which might not be null-terminated). |
| `char *strpbrk(const char *s1, const char *s2);` | `string.h` | Returns a pointer to the first occurrence in s1 of any of the characters in s2 (or returns null). |
| `char *strrchr(const char *s, int c);` | `string.h` | Returns a pointer to the last occurrence of the character c in string s (or returns null). |
| `size_t strspn(const char *s1, const char *s2);` | `string.h` | Returns the length of the initial segment of s1 that consists entirely of characters from s2. |
| `char *strstr(const char *s1, const char *s2);` | `string.h` | Scans s1 for the first occurrence of the substring s2. |
| `double strtod(const char *s, char **endptr);` | `stdlib.h` | Converts string s to a double value; if endptr is not null, it sets *endptr to point to the character that stopped the scan. |
| `char *strtok(char *s1, const char *s2);` | `string.h` | Searches s1 for tokens, which are separated by delimiters defined in s2. |
| `long int strtol(const char *s, char **endptr, int radix);` | `stdlib.h` | Converts a string s to a long int value in the given radix; if endptr is not null, it sets *endptr to point to the character that stopped the scan. |
| `unsigned long int strtoul(const char *s, char **endptr, int radix);` | `stdlib.h` | Converts a string s to an unsigned long int value in the given radix; if endptr is not null, it sets *endptr to point to the character that stopped the scan. |
| `size_t strxfrm(char *s1, const char *s2, size_t n);` | `string.h` | Transforms strings so that strcmp of new strings has the same result as strcoll of original strings. Changes up to n characters of s1. |