| USB | Description | Guideline |
|---|---|---|
| 30 | The results of the `frexp` functions when the specified value is not a floating-point number (7.12.6.4). | |
| 31 | The numeric result of the `ilogb` functions when the correct value is outside the range of the return type (7.12.6.5, F.10.3.5). | |
| 32 | The result of rounding when the value is out of range (7.12.9.5, 7.12.9.7, F.10.6.5). | |
| 33 | The value stored by the `remquo` functions in the object pointed to by `quo` when `y` is zero (7.12.10.3). | |
| 34 | Whether a comparison macro argument that is represented in a format wider than its semantic type is converted to the semantic type (7.12.14). | |
| 35 | Whether `setjmp` is a macro or an identifier with external linkage (7.13). | DCL37-C |
| 36 | Whether `va_copy` and `va_end` are macros or identifiers with external linkage (7.16.1). | DCL37-C |
| 37 | The hexadecimal digit before the decimal point when a non-normalized floating-point number is printed with an `a` or `A` conversion specifier (7.21.6.1, 7.29.2.1). | |
| 38 | The value of the file position indicator after a successful call to the `ungetc` function for a text stream, or the `ungetwc` function for any stream, until all pushed-back characters are read or discarded (7.21.7.10, 7.29.3.10). | |
| 39 | The details of the value stored by the `fgetpos` function (7.21.9.1). | |
| 40 | The details of the value returned by the `ftell` function for a text stream (7.21.9.4). | |
| 41 | Whether the `strtod`, `strtof`, `strtold`, `wcstod`, `wcstof`, and `wcstold` functions convert a minus-signed sequence to a negative number directly or by negating the value resulting from converting the corresponding unsigned sequence (7.22.1.3, 7.29.4.1.1). | |
| 42 | The order and contiguity of storage allocated by successive calls to the `calloc`, `malloc`, and `realloc` functions (7.22.3). | |
| 43 | The amount of storage allocated by a successful call to the `calloc`, `malloc`, and `realloc` function when 0 bytes was requested (7.22.3). | MEM04-C |
| 44 | Whether a call to the `atexit` function that does not happen before the `exit` function is called will succeed (7.22.4.2). | |
| 45 | Whether a call to the `at_quick_exit` function that does not happen before the `quick_exit` function is called will succeed (7.22.4.3). | |
| 46 | Which of two elements that compare as equal is matched by the `bsearch` function (7.22.5.1). | |