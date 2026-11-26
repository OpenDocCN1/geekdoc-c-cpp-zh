
```c
/* Handle error */
}
c = getc(fptr);
if (c == EOF) {
/* Handle error */
}

if (fclose(fptr) == EOF) {
/* Handle error */
}
}
```

### 10.8.3 Noncompliant Code Example (putc())

In this noncompliant example, `putc()` is called with an expression as the stream argument. If `putc()` is implemented as a macro, this expression might be evaluated multiple times.

```c
#include <stdio.h>

void func(const char *file_name) {
    FILE *fptr = NULL;
    int c = 'a';

    while (c != 'z') {
        if (putc(c++, fptr ? fptr :
                (fptr = fopen(file_name, "w"))) == EOF) {
        /* Handle error */
        }
    }

    if (fclose(fptr) == EOF) {
    /* Handle error */
    }
}
```

This noncompliant code example might appear safe even if the `putc()` macro evaluates its stream argument multiple times, as the ternary conditional expression ostensibly prevents multiple calls to `fopen()`. However, the assignment to `fptr` and the evaluation of `fptr` as the controlling expression of the ternary conditional expression can take place between the same sequence points, resulting in undefined behavior (a violation of EXP30-C. Do not depend on the order of evaluation for side effects). This code also violates ERR33-C. Detect and handle standard library errors because it fails to check the return value from `fopen()`.

### 10.8.4 Compliant Solution (putc())

In this compliant solution, the stream argument to `putc()` no longer has side effects:

```c
#include <stdio.h>

void func(const char *file_name) {
    int c = 'a';
    FILE *fptr = fopen(file_name, "w");

    if (fptr == NULL) {
        /* Handle error */
    }

    while (c <= 'z') {
        if (putc(c++, fptr) == EOF) {
            /* Handle error */
        }
    }

    if (fclose(fptr) == EOF) {
        /* Handle error */
    }
}
```

The expression `c++` is perfectly safe because `putc()` guarantees to evaluate its character argument exactly once.

NOTE: The output of this compliant solution differs depending on the character set. For example, when run on a machine using an ASCII-derived code set such as ISO-8859 or Unicode, this solution will print out the 26 lowercase letters of the English alphabet. However, if run with an EBCDIC-based code set, such as Codepage 037 or Codepage 285, punctuation marks or symbols may be output between the letters.

### 10.8.5 Risk Assessment

Using an expression that has side effects as the stream argument to `getc()`, `putc()`, or `getwc()` can result in unexpected behavior and abnormal program termination.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| FIO41-C | Low | Unlikely | Medium | P2 | L3 |

### 10.8.6 Related Guidelines

| CERT C Secure Coding Standard | |
|---|---|
| | FIO24-C. Do not open a file that is already open |
| | EXP30-C. Do not depend on the order of evaluation for side effects |

## 10.9 FIO42-C. Close files when they are no longer needed

A call to the `fopen()` or `freopen()` function must be matched with a call to `fclose()` before the lifetime of the last pointer that stores the return value of the call has ended or before normal program termination, whichever occurs first.

In general, this rule should also be applied to other functions with open and close resources, such as the POSIX `open()` and `close()` functions, or the Microsoft Windows `CreateFile()` and `CloseHandle()` functions.

### 10.9.1 Noncompliant Code Example

This code example is noncompliant because the file opened by the call to `fopen()` is not closed before function `func()` returns:

```c
#include <stdio.h>

int func(const char *filename) {
  FILE *f = fopen(filename, "r");
  if (NULL == f) {
    return -1;
  }

  /* ... ... */

  return 0;
}
```

### 10.9.2 Compliant Solution

In this compliant solution, the file pointed to by `f` is closed before returning to the caller:

```c
#include <stdio.h>

int func(const char *filename) {
  FILE *f = fopen(filename, "r");
  if (NULL == f) {
    return -1;
  }

  /* ... ... */

  if (fclose(f) == EOF) {
    return -1;
  }

  return 0;
}
```

### 10.9.3 Noncompliant Code Example (exit())

This code example is noncompliant because the resource allocated by the call to fopen() is not closed before the program terminates. Although exit() closes the file, the program has no way of determining if an error occurs while flushing or closing the file.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *f = fopen(filename, "w");
    if (NULL == f) {
        exit(EXIT_FAILURE);
    }

    /* ... ... */

    exit(EXIT_SUCCESS);
}
```

### 10.9.4 Compliant Solution (exit())

In this compliant solution, the program closes f explicitly before calling exit(), allowing any error that occurs when flushing or closing the file to be handled appropriately:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *f = fopen(filename, "w");
    if (NULL == f) {
        /* Handle error */
    }

    /* ... */
    if (fclose(f) == EOF) {
        /* Handle error */
    }

    exit(EXIT_SUCCESS);
}
```

### 10.9.5 Noncompliant Code Example (POSIX)

This code example is noncompliant because the resource allocated by the call to open() is not closed before function func() returns:

```c
#include <stdio.h>
#include <fcntl.h>

int func(const char *filename) {
    int fd = open(filename, O_RDONLY, S_IRUSR);
    if (-1 == fd) {
        return -1;
    }
/* ... */
return 0;
}
```

### 10.9.6 Compliant Solution (POSIX)

In this compliant solution, `fd` is closed before returning to the caller:

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int func(const char *filename) {
    int fd = open(filename, O_RDONLY, S_IRUSR);
    if (-1 == fd) {
        return -1;
    }

    /* ... */

    if (-1 == close(fd)) {
        return -1;
    }

    return 0;
}
```

### 10.9.7 Noncompliant Code Example (Windows)

In this noncompliant code example, the file opened by the Microsoft Windows CreateFile() function is not closed before func() returns:

```c
#include <Windows.h>

int func(LPCTSTR filename) {
    HANDLE hFile = CreateFile(filename, GENERIC_READ, 0, NULL,
                              OPEN_EXISTING,
                              FILE_ATTRIBUTE_NORMAL, NULL);

    if (INVALID_HANDLE_VALUE == hFile) {
        return -1;
    }

    /* ... */

    return 0;
}
```

### 10.9.8 Compliant Solution (Windows)

In this compliant solution, hFile is closed by invoking the CloseHandle() function before returning to the caller:

```c
#include <Windows.h>

int func(LPCTSTR filename) {
    HANDLE hFile = CreateFile(filename, GENERIC_READ, 0, NULL,
                              OPEN_EXISTING,
                              FILE_ATTRIBUTE_NORMAL, NULL);
    if (INVALID_HANDLE_VALUE == hFile) {
        return -1;
    }
    /* ... ... */
    if (!CloseHandle(hFile)) {
        return -1;
    }

    return 0;
}
```

### 10.9.9 Risk Assessment

Failing to properly close files may allow an attacker to exhaust system resources and can increase the risk that data written into in-memory file buffers will not be flushed in the event of abnormal program termination.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| FIO42-C | Medium | Unlikely | Medium | P4 | L3 |

### 10.9.10 Related Guidelines

| Guideline | Description |
|---|---|
| SEI CERT C++ Coding Standard | FIO51-CPP. Close files when they are no longer needed |
| CERT Oracle Secure Coding Standard for Java | FIO04-J. Release resources when they are no longer needed |
| ISO/IEC TS 17961:2013 | Failing to close files or free dynamic memory when they are no longer needed [fileclose] |
| MITRE CWE | CWE-404, Improper Resource Shutdown or Release |

### 10.9.11 Bibliography

| Reference | Details |
|---|---|
| [IEEE Std 1003.1:2013] | XSH, System Interfaces, open |

## 10.10 FIO44-C. Only use values for fsetpos() that are returned from fgetpos()

The C Standard, 7.21.9.3 [ISO/IEC 9899:2011], defines the following behavior for `fsetpos()`:

> The `fsetpos` function sets the `mbstate_t` object (if any) and file position indicator for the stream pointed to by `stream` according to the value of the object pointed to by `pos`, which shall be a value obtained from an earlier successful call to the `fgetpos` function on a stream associated with the same file.

Invoking the `fsetpos()` function with any other values for `pos` is undefined behavior.

### 10.10.1 Noncompliant Code Example

This noncompliant code example attempts to read three values from a file and then set the file position pointer back to the beginning of the file:

```c
#include <stdio.h>
#include <string.h>

int opener(FILE *file) {
int rc;
fpos_t offset;

memset(&offset, 0, sizeof(offset));

if (file == NULL) {
return -1;
}

/* Read in data from file */
rc = fsetpos(file, &offset);
if (rc != 0) {
return rc;
}

return 0;
}
```

Only the return value of an `fgetpos()` call is a valid argument to `fsetpos()`; passing a value of type `fpos_t` that was created in any other way is undefined behavior.
