

Finally, subclause 7.24.6.2, paragraph 4 [ISO/IEC 9899:2011], states

> The `strerror` function returns a pointer to the string, the contents of which are locale-specific. The array pointed to shall not be modified by the program, but may be overwritten by a subsequent call to the `strerror` function.

Altering the string returned by `strerror()` is undefined behavior. (See undefined behavior 184.)

### 11.1.1 Noncompliant Code Example (getenv())

This noncompliant code example modifies the string returned by `getenv()` by replacing all double quotation marks (") with underscores (_):

```c
#include <stdio.h>

void trstr(char *c_str, char orig, char rep) {
    while (*c_str != '\0') {
        if (*c_str == orig) {
            *c_str = rep;
        }
        ++c_str;
    }
}

void func(void) {
    char *env = getenv("TEST_ENV");
    if (env == NULL) {
        /* Handle error */
    }
    trstr(env, '"', '_');
}
```

### 11.1.2 Compliant Solution (getenv()) (Environment Not Modified)

If the programmer does not intend to modify the environment, this compliant solution demonstrates how to modify a copy of the return value:

```c
#include <stdio.h>
#include <string.h>

void trstr(char *c_str, char orig, char rep) {
    while (*c_str != '\0') {
        if (*c_str == orig) {
            *c_str = rep;
        }
        ++c_str;
    }
}

void func(void) {
    const char *env;
    char *copy_of_env;

    env = getenv("TEST_ENV");
    if (env == NULL) {
        /* Handle error */
    }

    copy_of_env = (char *)malloc(strlen(env) + 1);
    if (copy_of_env == NULL) {
        /* Handle error */
    }

    strcpy(copy_of_env, env);
    trstr(copy_of_env, '"', '_');
    /* ... */
    free(copy_of_env);
}
```

### 11.1.3 Compliant Solution (getenv()) (Modifying the Environment in POSIX)

If the programmer's intent is to modify the environment, this compliant solution, which saves the altered string back into the environment by using the POSIX setenv() and strdup() functions, can be used:

```c
#include <stdio.h>
#include <string.h>

void trstr(char *c_str, char orig, char rep) {
    while (*c_str != '\0') {
        if (*c_str == orig) {
            *c_str = rep;
        }
        ++c_str;
    }
}

void func(void) {
    const char *env;
    char *copy_of_env;

    env = getenv("TEST_ENV");
    if (env == NULL) {
        /* Handle error */
    }

    copy_of_env = strdup(env);
    if (copy_of_env == NULL) {
        /* Handle error */
    }

    trstr(copy_of_env, '"', '_');
    if (setenv("TEST_ENV", copy_of_env, 1) != 0) {
        /* Handle error */
    }
    /* ... */
    free(copy_of_env);
}
```

### 11.1.4 Noncompliant Code Example (localeconv())

In this noncompliant example, the object returned by localeconv() is directly modified:

```c
#include <locale.h>
void f2(void) {
    struct lconv *conv = localeconv();
    if ('\0' == conv->decimal_point[0]) {
        conv->decimal_point = ".";
    }
}
```

### 11.1.5 Compliant Solution (localeconv()) (Copy)

This compliant solution modifies a copy of the object returned by localeconv():

```c
#include <locale.h>
#include <stdlib.h>
#include <string.h>
void f2(void) {
    const struct lconv *conv = localeconv();
    if (conv == NULL) {
        /* Handle error */
    }
    struct lconv *copy_of_conv = (struct lconv *)malloc(
        sizeof(struct lconv));
    if (copy_of_conv == NULL) {
        /* Handle error */
    }
    memcpy(copy_of_conv, conv, sizeof(struct lconv));
    if ('\0' == copy_of_conv->decimal_point[0]) {
        copy_of_conv->decimal_point = ".";
    }
    /* ... ... */
    free(copy_of_conv);
}
```

### 11.1.6 Risk Assessment

Modifying the object pointed to by the return value of getenv(), setlocale(), localeconv(), asctime(), or strerror() is undefined behavior. Even if the modification succeeds, the modified object can be overwritten by a subsequent call to the same function.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ENV30-C | Low | Probable | Medium | P4 | L3 |

### 11.1.7 Related Guidelines

| | |
|---|---|
| ISO/IEC TS 17961:2013 | Modifying the string returned by getenv, localeconv, setlocale, and strerror [libmod] |

### 11.1.8 Bibliography

| [IEEE Std 1003.1:2013] | XSH, System Interfaces, getenv<br>XSH, System Interfaces, setlocale<br>XSH, System Interfaces, localeconv |
| [ISO/IEC 9899:2011] | 7.11.1.1, "The setlocale Function"<br>7.11.2.1, "The localeconv Function"<br>7.22.4.6, "The getenv Function"<br>7.24.6.2, "The strerror Function" |

## 11.2 ENV31-C. Do not rely on an environment pointer following an operation that may invalidate it

Some implementations provide a nonportable environment pointer that is valid when `main()` is called but may be invalidated by operations that modify the environment.

The C Standard, J.5.1 [ISO/IEC 9899:2011], states

> In a hosted environment, the main function receives a third argument, `char *envp[]`, that points to a null-terminated array of pointers to `char`, each of which points to a string that provides information about the environment for this execution of the program.

Consequently, under a hosted environment supporting this common extension, it is possible to access the environment through a modified form of `main()`:

```c
main(int argc, char *argv[], char *envp[]) { /* ... */ }
```

However, modifying the environment by any means may cause the environment memory to be re-allocated, with the result that `envp` now references an incorrect location. For example, when compiled with GCC 4.8.1 and run on a 32-bit Intel GNU/Linux machine, the following code,

```c
#include <stdio.h>
#include <stdlib.h>

extern char **environ;

int main(int argc, const char *argv[], const char *envp[]) {
    printf("environ: %p\n", environ);
    printf("envp: %p\n", envp);
    setenv("MY_NEW_VAR", "new-value", 1);
    puts("--Added MY_NEW_VAR--");
    printf("environ: %p\n", environ);
    printf("envp: %p\n", envp);
    return 0;
}
```

yields

```
% ./envp-environ
environ: 0xbf8656ec
envp: 0xbf8656ec
--Added MY_NEW_VAR--
environ: 0x804a008
envp: 0xbf8656ec
```

It is evident from these results that the environment has been relocated as a result of the call to setenv(). The external variable environ is updated to refer to the current environment; the envp parameter is not.

An environment pointer may also become invalidated by subsequent calls to getenv(). (See ENV34-C. Do not store pointers returned by certain functions for more information.)

### 11.2.1 Noncompliant Code Example (POSIX)

After a call to the POSIX setenv() function or to another function that modifies the environment, the envp pointer may no longer reference the current environment. The Portable Operating System Interface (POSIX®), Base Specifications, Issue 7 [IEEE Std 1003.1:2013],

> Unanticipated results may occur if setenv() changes the external variable environ. In particular, if the optional envp argument to main() is present, it is not changed, and thus may point to an obsolete copy of the environment (as may any other copy of environ).

This noncompliant code example accesses the envp pointer after calling setenv():

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char *argv[], const char *envp[]) {
    if (setenv("MY_NEW_VAR", "new_value", 1) != 0) {
        /* Handle error */
    }

    if (envp != NULL) {
        for (size_t i = 0; envp[i] != NULL; ++i) {
            puts(envp[i]);
        }
    }

    return 0;
}
```

Because envp may no longer point to the current environment, this program has undefined behavior.

### 11.2.2 Compliant Solution (POSIX)

Use environ in place of envp when defined:

```c
#include <stdio.h>
#include <stdlib.h>

extern char **environ;

int main(void) {
    if (setenv("MY_NEW_VAR", "new_value", 1) != 0) {
        /* Handle error */
    }
    if (environ != NULL) {
        for (size_t i = 0; environ[i] != NULL; ++i) {
            puts(environ[i]);
        }
    }
    return 0;
}
```

### 11.2.3 Noncompliant Code Example (Windows)

After a call to the Windows _putenv_s() function or to another function that modifies the environment, the envp pointer may no longer reference the environment.

According to the Visual C++ reference [MSDN]

> The environment block passed to main and wmain is a “frozen” copy of the current environment. If you subsequently change the environment via a call to _putenv or _wputenv, the current environment (as returned by getenv / wgetenv and the _environ / _wenviron variable) will change, but the block pointed to by envp will not change.

This noncompliant code example accesses the envp pointer after calling _putenv_s():

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char *argv[], const char *envp[]) {
    if (_putenv_s("MY_NEW_VAR", "new_value") != 0) {
        /* Handle error */
    }
    if (envp != NULL) {
        for (size_t i = 0; envp[i] != NULL; ++i) {
            puts(envp[i]);
        }
    }
    return 0;
}
```

Because envp no longer points to the current environment, this program has undefined behavior.

