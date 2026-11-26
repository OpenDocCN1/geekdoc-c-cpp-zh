
- The byte I/O functions, wide-character I/O functions, and multibyte conversion functions store the value of the macro `EILSEQ` in `errno` if and only if an encoding error occurs.
- On failure, `fgetpos()` and `fsetpos()` return nonzero and store an implementation-defined positive value in `errno`.
- On failure, `ftell()` returns -1L and stores an implementation-defined positive value in `errno`.
- The `perror()` function maps the error number in `errno` to a message and writes it to `stderr`.

The POSIX.1 standard defines the use of `errno` by many more functions (including the C standard library function). POSIX also has a small set of functions that are exceptions to the rule. These functions have no return value reserved to indicate an error, but they still set `errno` on error. To detect an error, an application must set `errno` to 0 before calling the function and check whether it is nonzero after the call. Affected functions include `strcoll()`, `strxfrm()`, `strerror()`, `wcscoll()`, `wcsxfrm()`, and `fwide()`. The C Standard allows these functions to set `errno` to a nonzero value on success. Consequently, this type of error checking should be performed only on POSIX systems.

### 13.1.6 Noncompliant Code Example (strtol())

This noncompliant code example fails to set `errno` to 0 before invoking `strtol()`. If an error occurs, `strtol()` returns a valid value (`ULONG_MAX`), so `errno` is the only means of determining if `strtol()` ran successfully.

```c
#include <errno.h>
#include <limits.h>
#include <stdlib.h>

void func(const char *c_str) {
    unsigned long number;
    char *endptr;

    number = strtol(c_str, &endptr, 0);
    if (endptr == c_str || (number == ULONG_MAX
        && errno == ERANGE)) {
        /* Handle error */
    } else {
        /* Computation succeeded */
    }
}
```

Any error detected in this manner may have occurred earlier in the program or may not represent an actual error.

### 13.1.7 Compliant Solution (strtol())

This compliant solution sets errno to 0 before the call to strtol() and inspects errno after the call:

```c
#include <errno.h>
#include <limits.h>
#include <stdio.h>

void func(const char *c_str) {
    unsigned long number;
    char *endptr;

    errno = 0;
    number = strtol(c_str, &endptr, 0);
    if (endptr == c_str || (number == ULONG_MAX
        && errno == ERANGE)) {
        /* Handle error */
    }
    /* Computation succeeded */
}
```

### 13.1.8 Noncompliant Code Example (fopen())

This noncompliant code example may fail to diagnose errors because fopen() might not set errno even if an error occurs:

```c
#include <errno.h>
#include <stdio.h>

void func(const char *filename) {
    FILE *fileptr;

    errno = 0;
    fileptr = fopen(filename, "rb");
    if (errno == 0) {
        /* Handle error */
    }
}
```

### 13.1.9 Compliant Solution (fopen(), C)

The C Standard makes no mention of errno when describing fopen(). In this compliant solution, the results of the call to fopen() are used to determine failure and errno is not checked:

```c
#include <stdio.h>

void func(const char *filename) {
    FILE *fileptr = fopen(filename, "rb");
    if (fileptr == NULL) {
	/* An error occurred in fopen() */
    }
}
```

### 13.1.10 Compliant Solution (fopen(), POSIX)

In this compliant solution, errno is checked only after an error has already been detected by another means:

```c
#include <errno.h>
#include <stdio.h>

void func(const char *filename) {
	FILE *fileptr;

	errno = 0;
	fileptr = fopen(filename, "rb");
	if (fileptr == NULL) {
		/*
		 * An error occurred in fopen(); now it's valid
		 * to examine errno.
		 */
		perror(filename);
	}
}
```

### 13.1.11 Risk Assessment

The improper use of errno may result in failing to detect an error condition or in incorrectly identifying an error condition when none exists.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR30-C | Medium | Probable | Medium | P8 | L2 |

### 13.1.12 Related Guidelines

| | |
| :--- | :--- |
| CERT C Secure Coding Standard | EXP12-C. Do not ignore values returned by functions |
| ISO/IEC TS 17961:2013 | Incorrectly setting and using errno [inverno] |
| MITRE CWE | CWE-456. Missing Initialization of a Variable |

### 13.1.13 Bibliography

| [Brainbell.com] | Macros and Miscellaneous Pitfalls |
| --- | --- |
| [Horton 1990] | Section 11, p. 168<br>Section 14, p. 254 |
| [IEEE Std 1003.1-2013] | XSH, System Interfaces, fopen |
| [Koenig 1989] | Section 5.4, p. 73 |
| [Summit 2005] | |

## 13.2 ERR32-C. Do not rely on indeterminate values of errno

According to the C Standard [ISO/IEC 9899:2011], the behavior of a program is undefined when

> the value of `errno` is referred to after a signal occurred other than as the result of calling the `abort` or `raise` function and the corresponding signal handler obtained a `SIG_ERR` return from a call to the `signal` function.

See undefined behavior 133.

A signal handler is allowed to call `signal()`; if that fails, `signal()` returns `SIG_ERR` and sets `errno` to a positive value. However, if the event that caused a signal was external (not the result of the program calling `abort()` or `raise()`), the only functions the signal handler may call are `_Exit()` or `abort()`, or it may call `signal()` on the signal currently being handled; if `signal()` fails, the value of `errno` is indeterminate.

This rule is also a special case of SIG31-C. Do not access shared objects in signal handlers. The object designated by `errno` is of static storage duration and is not a `volatile sig_atomic_t`. As a result, performing any action that would require `errno` to be set would normally cause undefined behavior. The C Standard, 7.14.1.1, paragraph 5, makes a special exception for `errno` in this case, allowing `errno` to take on an indeterminate value but specifying that there is no other undefined behavior. This special exception makes it possible to call `signal()` from within a signal handler without risking undefined behavior, but the handler, and any code executed after the handler returns, must not depend on the value of `errno` being meaningful.

### 13.2.1 Noncompliant Code Example

The `handler()` function in this noncompliant code example attempts to restore default handling for the signal indicated by `signum`. If the request to set the signal to default can be honored, the `signal()` function returns the value of the signal handler for the most recent successful call to the `signal()` function for the specified signal. Otherwise, a value of `SIG_ERR` is returned and a positive value is stored in `errno`. Unfortunately, the value of `errno` is indeterminate because the `handler()` function is called when an external signal is raised, so any attempt to read `errno` (for example, by the `perror()` function) is undefined behavior:

```c
#include <signal.h>
#include <stdlib.h>
#include <stdio.h>

typedef void (*pfv)(int);

void handler(int signum) {
  pfv old_handler = signal(signum, SIG_DFL);
  if (old_handler == SIG_ERR) {
    perror("SIGINT handler"); /* Undefined behavior */
    /* Handle error */
  }
}

int main(void) {
    pfv old_handler = signal(SIGINT, handler);
    if (old_handler == SIG_ERR) {
        perror("SIGINT handler");
        /* Handle error */
    }

    /* Main code loop */

    return EXIT_SUCCESS;
}
```

The call to perror() from handler() also violates SIG30-C. Call only asynchronous-safe functions within signal handlers.

### 13.2.2 Compliant Solution

This compliant solution does not reference errno and does not return from the signal handler if the signal() call fails:

```c
#include <signal.h>
#include <stdlib.h>
#include <stdio.h>

typedef void (*pfv)(int);

void handler(int signum) {
    pfv old_handler = signal(signum, SIG_DFL);
    if (old_handler == SIG_ERR) {
        abort();
    }
}

int main(void) {
    pfv old_handler = signal(SIGINT, handler);
    if (old_handler == SIG_ERR) {
        perror("SIGINT handler");
        /* Handle error */
    }

    /* Main code loop */

    return EXIT_SUCCESS;
}
```
