
### 11.4.9 Related Guidelines

| CERT C Secure Coding Standard | ENV03-C. Sanitize the environment when invoking external programs. |
| SEI CERT C++ Coding Standard | ENV02-CPP. Do not call system() if you do not need a command processor |
| CERT Oracle Secure Coding Standard for Java | IDS07-J. Sanitize untrusted data passed to the Runtime.exec() method |
| ISO/IEC TR 24772:2013 | Unquoted Search Path or Element [XZQ] |
| ISO/IEC TS 17961:2013 | Calling system [syscall] |
| MITRE CWE | CWE-78, Improper Neutralization of Special Elements Used in an OS Command (aka “OS Command Injection”) CWE-88, Argument Injection or Modification |

### 11.4.10 Bibliography

| [IEEE Std 1003.1:2013] | XSH, System Interfaces, exec<br>XSH, System Interfaces, popen<br>XSH, System Interfaces, unlink |
| [Wheeler 2004] | |

## 11.5 ENV34-C. Do not store pointers returned by certain functions

The C Standard, 7.22.4.6, paragraph 4 [ISO/IEC 9899:2011], states

> The `getenv` function returns a pointer to a string associated with the matched list member. The string pointed to shall not be modified by the program but may be overwritten by a subsequent call to the `getenv` function.

This paragraph gives an implementation the latitude, for example, to return a pointer to a statically allocated buffer. Consequently, do not store this pointer because the string data it points to may be overwritten by a subsequent call to the `getenv()` function or invalidated by modifications to the environment. This string should be referenced immediately and discarded. If later use is anticipated, the string should be copied so the copy can be safely referenced as needed.

The `getenv()` function is not thread-safe. Make sure to address any possible race conditions resulting from the use of this function.

The `asctime()`, `localeconv()`, `setlocale()`, and `strerror()` functions have similar restrictions. Do not access the objects returned by any of these functions after a subsequent call.

### 11.5.1 Noncompliant Code Example

This noncompliant code example attempts to compare the value of the `TMP` and `TEMP` environment variables to determine if they are the same:

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

void func(void) {
    char *tmpvar;
    char *tempvar;

    tmpvar = getenv("TMP");
    if (!tmpvar) {
        /* Handle error */
    }

    tempvar = getenv("TEMP");
    if (!tempvar) {
        /* Handle error */
    }

    if (strcmp(tmpvar, tempvar) == 0) {
        printf("TMP and TEMP are the same.\n");
    } else {
        printf("TMP and TEMP are NOT the same.\n");
    }
}
```

This code example is noncompliant because the string referenced by `tmpvar` may be overwritten as a result of the second call to the `getenv()` function. As a result, it is possible that both `tmpvar` and `tempvar` will compare equal even if the two environment variables have different values.

### 11.5.2 Compliant Solution

This compliant solution uses the `malloc()` and `strcpy()` functions to copy the string returned by `getenv()` into a dynamically allocated buffer:

```c
#include <stdlib.h>
#include <string.h>
#include <stdio.h>

void func(void) {
  char *tmpvar;
  char *tempvar;

  const char *temp = getenv("TMP");
  if (temp != NULL) {
    tmpvar = (char *)malloc(strlen(temp)+1);
    if (tmpvar != NULL) {
      strcpy(tmpvar, temp);
    } else {
      /* Handle error */
    }
  } else {
    /* Handle error */
  }

  temp = getenv("TEMP");
  if (temp != NULL) {
    tempvar = (char *)malloc(strlen(temp)+1);
    if (tempvar != NULL) {
      strcpy(tempvar, temp);
    } else {
      /* Handle error */
    }
  } else {
    /* Handle error */
  }

  if (strcmp(tmpvar, tempvar) == 0) {
    printf("TMP and TEMP are the same.\n");
  } else {
    printf("TMP and TEMP are NOT the same.\n");
  }

  free(tmpvar);
  free(tempvar);
}
```

### 11.5.3 Compliant Solution (Annex K)

The C Standard, Annex K, provides the `getenv_s()` function for getting a value from the current environment. However, `getenv_s()` can still have data races with other threads of execution that modify the environment list.

```c
#define __STDC_WANT_LIB_EXT1__ 1
#include <errno.h>
#include <stdlib.h>
#include <string.h>
#include <stdio.h>

void func(void) {
  char *tmpvar;
  char *tempvar;
  size_t requiredSize;
  errno_t err;

  err = getenv_s(&requiredSize, NULL, 0, "TMP");

  if (err) {
    /* Handle error */
  }

  tmpvar = (char *)malloc(requiredSize);
  if (!tmpvar) {
    /* Handle error */
  }

  err = getenv_s(&requiredSize, tmpvar, requiredSize, "TMP");

  if (err) {
    /* Handle error */
  }

  err = getenv_s(&requiredSize, NULL, 0, "TEMP");
  if (err) {
    /* Handle error */
  }

  tempvar = (char *)malloc(requiredSize);
  if (!tempvar) {
    /* Handle error */
  }

  err = getenv_s(&requiredSize, tempvar, requiredSize, "TEMP");

  if (err) {
    /* Handle error */
  }

  if (strcmp(tmpvar, tempvar) == 0) {
    printf("TMP and TEMP are the same.\n");
  } else {
    printf("TMP and TEMP are NOT the same.\n");
  }
  free(tmpvar);
  tmpvar = NULL;
  free(tempvar);
  tempvar = NULL;
}
```

### 11.5.4 Compliant Solution (Windows)

Microsoft Windows provides the _dupenv_s() and _wdupenv_s() functions for getting a value from the current environment [MSDN]. The _dupenv_s() function searches the list of environment variables for a specified name. If the name is found, a buffer is allocated; the variable's value is copied into the buffer, and the buffer's address and number of elements are returned. The _dupenv_s() and _wdupenv_s() functions provide more convenient alternatives to getenv_s() and _wgetenv_s() because each function handles buffer allocation directly.

The caller is responsible for freeing any allocated buffers returned by these functions by calling free().

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>
#include <stdlib.h>

void func(void) {
  char *tmpvar;
  char *tempvar;
  size_t len;

  errno_t err = _dupenv_s(&tmpvar, &len, "TMP");
  if (err) {
    /* Handle error */
  }

  err = _dupenv_s(&tempvar, &len, "TEMP");
  if (err) {
    /* Handle error */
  }

  if (strcmp(tmpvar, tempvar) == 0) {
    printf("TMP and TEMP are the same.\n");
  } else {
    printf("TMP and TEMP are NOT the same.\n");
  }
  free(tmpvar);
  tmpvar = NULL;
  free(tempvar);
  tempvar = NULL;
}
```

### 11.5.5 Compliant Solution (POSIX)

POSIX provides the `strdup()` function, which can make a copy of the environment variable string [IEEE Std 1003.1:2013]. The `strdup()` function is also included in *Extensions to the C Library—Part II* [ISO/IEC TR 24731-2:2010].

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

void func(void) {
    char *tmpvar;
    char *tempvar;

    const char *temp = getenv("TMP");
    if (temp != NULL) {
        tmpvar = strdup(temp);
        if (tmpvar == NULL) {
            /* Handle error */
        }
    } else {
        /* Handle error */
    }

    temp = getenv("TEMP");
    if (temp != NULL) {
        tempvar = strdup(temp);
        if (tempvar == NULL) {
            /* Handle error */
        }
    } else {
        /* Handle error */
    }

    if (strcmp(tmpvar, tempvar) == 0) {
        printf("TMP and TEMP are the same.\n");
    } else {
        printf("TMP and TEMP are NOT the same.\n");
    }

    free(tmpvar);
    tempvar = NULL;
    free(tempvar);
    tempvar = NULL;
}
```

### 11.5.6 Risk Assessment

Storing the pointer to the string returned by `getenv()`, `localeconv()`, `setlocale()`, or `strerror()` can result in overwritten data.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ENV34-C | Low | Probable | Medium | P4 | L3 |

### 11.5.7 Related Guidelines

| C Secure Coding Standard | ENV00-C. Do not store objects that can be overwritten by multiple calls to getenv() and similar functions |
|---|---|
| ISO/IEC TR 24731-2 | 5.3.1.1, “The strdup Function” |
| ISO/IEC TS 17961:2013 | Using an object overwritten by getenv, localeconv, setlocale, and strerror [libuse] |

### 11.5.8 Bibliography

| [IEEE Std 1003.1:2013] | Chapter 8, “Environment Variables” XSH, System Interfaces, strdup |
|---|---|
| [ISO/IEC 9899:2011] | Subclause 7.22.4, “Communication with the Environment” Subclause 7.22.4.6, “The getenv Function” Subclause K.3.6.2.1, “The getenv_s Function” |
| [MSDN] | _dupenv_s(), _wdupenv_s() |
| [Viega 2003] | Section 3.6, “Using Environment Variables Securely” |
