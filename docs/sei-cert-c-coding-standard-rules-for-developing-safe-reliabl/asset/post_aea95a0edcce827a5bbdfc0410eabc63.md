
## 13.2.3 Noncompliant Code Example (POSIX)

POSIX is less restrictive than C about what applications can do in signal handlers. It has a long list of asynchronous-safe functions that can be called. (See SIG30-C. Call only asynchronous-safe functions within signal handlers.) Many of these functions set errno on error, which can lead to a signal handler being executed between a call to a failed function and the subsequent inspection of errno. Consequently, the value inspected is not the one set by that function but the one set by a function call in the signal handler. POSIX applications can avoid this problem by ensuring that signal handlers containing code that might alter errno always save the value of errno on entry and restore it before returning.

The signal handler in this noncompliant code example alters the value of errno. As a result, it can cause incorrect error handling if executed between a failed function call and the subsequent inspection of errno:

```
#include <signal.h>
#include <stdio.h>
#include <errno.h>
#include <sys/wait.h>

void reaper(int signum) {
    errno = 0;
    for (;;) {
        int rc = waitpid(-1, NULL, WNOHANG);
        if ((0 == rc) || (-1 == rc && EINTR != errno)) {
            break;
        }
    }
    if (ECHILD != errno) {
        /* Handle error */
    }
}

int main(void) {
    struct sigaction act;
    act.sa_handler = reaper;
    act.sa_flags = 0;
    if (sigemptyset(&act.sa_mask) != 0) {
        /* Handle error */
    }
    if (sigaction(SIGCHLD, &act, NULL) != 0) {
        /* Handle error */
    }
    /* ... */
    return EXIT_SUCCESS;
}
```

## 13.2.4 Compliant Solution (POSIX)

This compliant solution saves and restores the value of errno in the signal handler:

```
#include <signal.h>
#include <stdio.h>
#include <errno.h>
#include <sys/wait.h>

void reaper(int signum) {
  errno_t save_errno = errno;
  errno = 0;
  for (;;) {
    int rc = waitpid(-1, NULL, WNOHANG);
    if ((0 == rc) || (-1 == rc && EINTR != errno)) {
      break;
    }
  }
  if (ECHILD != errno) {
    /* Handle error */
  }
  errno = save_errno;
}

int main(void) {
  struct sigaction act;
  act.sa_handler = reaper;
  act.sa_flags = 0;
  if (sigemptyset(&act.sa_mask) != 0) {
    /* Handle error */
  }

  if (sigaction(SIGCHLD, &act, NULL) != 0) {
    /* Handle error */
  }

  /* ... ... */

  return EXIT_SUCCESS;
}
```

## 13.2.5 Risk Assessment

Referencing indeterminate values of errno is undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR32-C | Low | Unlikely | Low | P3 | L3 |

## 13.2.6 Related Guidelines

| CERT C Secure Coding Standard | SIG30-C. Call only asynchronous-safe functions within signal handlers |
| | SIG31-C. Do not access shared objects in signal handlers |

## 13.2.7 Bibliography

| [ISO/IEC 9899:2011] | Subclause 7.14.1.1, “The signal Function” |

## 13.3 ERR33-C. Detect and handle standard library errors

The majority of the standard library functions, including I/O functions and memory allocation functions, return either a valid value or a value of the correct return type that indicates an error (for example, -1 or a null pointer). Assuming that all calls to such functions will succeed and failing to check the return value for an indication of an error is a dangerous practice that may lead to unexpected or undefined behavior when an error occurs. It is essential that programs detect and appropriately handle all errors in accordance with an error-handling policy, as discussed in ERR00-C. Adopt and implement a consistent and comprehensive error-handling policy.

The successful completion or failure of each of the standard library functions listed in the following table shall be determined either by comparing the function's return value with the value listed in the column labeled "Error Return" or by calling one of the library functions mentioned in the footnotes.

### Standard Library Functions

| Function | Successful Return | Error Return |
|---|---|---|
| aligned_alloc() | Pointer to space | NULL |
| asctime_s() | 0 | Nonzero |
| at_quick_exit() | 0 | Nonzero |
| atexit() | 0 | Nonzero |
| bsearch() | Pointer to matching element | NULL |
| bsearch_s() | Pointer to matching element | NULL |
| btowc() | Converted wide character | WEOF |
| c16rtomb() | Number of bytes | (size_t)(-1) |
| c32rtomb() | Number of bytes | (size_t)(-1) |
| calloc() | Pointer to space | NULL |
| clock() | Processor time | (clock_t)(-1) |
| cnd_broadcast() | thrd_success | thrd_error |
| cnd_init() | thrd_success | thrd_nomem OR thrd_error |
| cnd_signal() | thrd_success | thrd_error |
| cnd_timedwait() | thrd_success | thrd_timedout OR thrd_error |
| cnd_wait() | thrd_success | thrd_error |
| ctime_s() | 0 | Nonzero |
| fclose() | 0 | EOF (negative) |
| fflush() | 0 | EOF (negative) |
| `fgetc()` | Character read | EOF⁵ |
| `fgetpos()` | 0 | Nonzero, errno > 0 |
| `fgets()` | Pointer to string | NULL |
| `fgetwc()` | Wide character read | WEOF⁵ |
| `fopen()` | Pointer to stream | NULL |
| `fopen_s()` | 0 | Nonzero |
| `fprintf()` | Number of characters (nonnegative) | Negative |
| `fprintf_s()` | Number of characters (nonnegative) | Negative |
| `fputc()` | Character written | EOF⁷ |
| `fputs()` | Nonnegative | EOF (negative) |
| `fputwc()` | Wide character written | WEOF |
| `fputws()` | Nonnegative | EOF (negative) |
| `fread()` | Elements read | Elements read |
| `freopen()` | Pointer to stream | NULL |
| `freopen_s()` | 0 | Nonzero |
| `fscanf()` | Number of conversions (nonnegative) | EOF (negative) |
| `fscanf_s()` | Number of conversions (nonnegative) | EOF (negative) |
| `fseek()` | 0 | Nonzero |
| `fsetpos()` | 0 | Nonzero, errno > 0 |
| `ftell()` | File position | -1L, errno > 0 |
| `fwprintf()` | Number of wide characters (nonnegative) | Negative |
| `fwprintf_s()` | Number of wide characters (nonnegative) | Negative |
| `fwrite()` | Elements written | Elements written |
| `fwscanf()` | Number of conversions (nonnegative) | EOF (negative) |
| `fwscanf_s()` | Number of conversions (nonnegative) | EOF (negative) |
| `getc()` | Character read | EOF⁵ |
| getchar() | Character read | EOF |
| getenv() | Pointer to string | NULL |
| getenv_s() | Pointer to string | NULL |
| gets_s() | Pointer to string | NULL |
| getwc() | Wide character read | WEOF |
| getwchar() | Wide character read | WEOF |
| gmtime() | Pointer to broken-down time | NULL |
| gmtime_s() | Pointer to broken-down time | NULL |
| localtime() | Pointer to broken-down time | NULL |
| localtime_s() | Pointer to broken-down time | NULL |
| malloc() | Pointer to space | NULL |
| mblen(), s != NULL | Number of bytes | -1 |
| mbrlen(), s != NULL | Number of bytes or status | (size_t)(-1) |
| mbrtoc16() | Number of bytes or status | (size_t)(-1), errno == EILSEQ |
| mbrtoc32() | Number of bytes or status | (size_t)(-1), errno == EILSEQ |
| mbrtowc(), s != NULL | Number of bytes or status | (size_t)(-1), errno == EILSEQ |
| mbsrtowcs() | Number of non-null elements | (size_t)(-1), errno == EILSEQ |
| mbsrtowcs_s() | 0 | Nonzero |
| mbstowcs() | Number of non-null elements | (size_t)(-1) |
| mbstowcs_s() | 0 | Nonzero |
| mbtowc(), s != NULL | Number of bytes | -1 |
| memchr() | Pointer to located character | NULL |
| mktime() | Calendar time | (time_t)(-1) |
| mtx_init() | thrd_success | thrd_error |
| mtx_lock() | thrd_success | thrd_error |
| mtx_timedlock() | thrd_success | thrd_timedout or thrd_error |
| mtx_trylock() | thrd_success | thrd_busy or thrd_error |
| mtx_unlock() | thrd_success | thrd_error |
| printf_s() | Number of characters (nonnegative) | Negative |
| putc() | Character written | EOF⁷ |
| putwc() | Wide character written | WEOF |
| raise() | 0 | Nonzero |
| realloc() | Pointer to space | NULL |
| remove() | 0 | Nonzero |
| rename() | 0 | Nonzero |
| setlocale() | Pointer to string | NULL |
| setvbuf() | 0 | Nonzero |
| scanf() | Number of conversions (nonnegative) | EOF (negative) |
| scanf_s() | Number of conversions (nonnegative) | EOF (negative) |
| signal() | Pointer to previous function | SIG_ERR, errno > 0 |
| snprintf() | Number of characters that would be written (nonnegative) | Negative |
| snprintf_s() | Number of characters that would be written (nonnegative) | Negative |
| sprintf() | Number of non-null characters written | Negative |
| sprintf_s() | Number of non-null characters written | Negative |
| sscanf() | Number of conversions (nonnegative) | EOF (negative) |
| sscanf_s() | Number of conversions (nonnegative) | EOF (negative) |
| strchr() | Pointer to located character | NULL |
| strerror_s() | 0 | Nonzero |
| strftime() | Number of non-null characters | 0 |
| strpbrk() | Pointer to located character | NULL |
| strrchr() | Pointer to located character | NULL |
| strstr() | Pointer to located string | NULL |
| strtod() | Converted value | 0, errno == ERANGE |
| strtof() | Converted value | 0, errno == ERANGE |
| strtoimax() | Converted value | INTMAX_MAX or INTMAX_MIN, errno == ERANGE |
| strtok() | Pointer to first character of a token | NULL |

⁶ By calling ferror() and feof()
⁷ By calling ferror()
