| Function Name | Return Value | errno Value |
|---|---|---|
| strtold(), wcstold() | 0 or HUGE_VALL | ERANGE |
| strtoimax(), wcstoimax() | INTMAX_MIN, INTMAX_MAX | ERANGE |

# ## 13.1.3 Library Functions that Do Not Promise to Set errno

The C Standard fails to document the behavior of `errno` for some functions. For example, the `setlocale()` function normally returns a null pointer in the event of an error, but no guarantees are made about setting `errno`.

After calling one of these functions, a program should not rely solely on the value of `errno` to determine if an error occurred. The function might have altered `errno`, but this does not ensure that `errno` will properly indicate an error condition.

# ## 13.1.4 Library Functions with Differing Standards Documentation

Some functions behave differently regarding `errno` in various standards. The `fopen()` function is one such example. When `fopen()` encounters an error, it returns a null pointer. The C Standard makes no mention of `errno` when describing `fopen()`. However, POSIX.1 declares that when `fopen()` encounters an error, it returns a null pointer and sets `errno` to a value indicating the error [IEEE Std 1003.1-2013]. The implication is that a program conforming to C but not to POSIX (such as a Windows program) should not check `errno` after calling `fopen()`, but a POSIX program may check `errno` if `fopen()` returns a null pointer.

# ## 13.1.5 Library Functions and errno

The following uses of `errno` are documented in the C Standard:

+   - Functions defined in `<complex.h>` may set `errno` but are not required to.
+   - For numeric conversion functions in the `strtod`, `strtol`, `wcstol`, and `wcstol` families, if the correct result is outside the range of representable values, an appropriate minimum or maximum value is returned and the value `ERANGE` is stored in `errno`. For floating-point conversion functions in the `strtod` and `wcstod` families, if an underflow occurs, whether `errno` acquires the value `ERANGE` is implementation-defined. If the conversion fails, 0 is returned and `errno` is not set.
+   - The numeric conversion function `atoi()` and those in the `atoi` family “need not affect the value of” `errno`.
+   - For mathematical functions in `<math.h>`, if the integer expression `math_errhandling & MATH_ERRNO` is nonzero, on a domain error, `errno` acquires the value `EDOM`; on an overflow with default rounding or if the mathematical result is an exact infinity from finite arguments, `errno` acquires the value `ERANGE`; and on an underflow, whether `errno` acquires the value `ERANGE` is implementation-defined.
+   - If a request made by calling `signal()` cannot be honored, a value of `SIG_ERR` is returned and a positive value is stored in `errno`.