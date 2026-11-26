# 11.2.4 Compliant Solution (Windows)

This compliant solution uses the _environ variable in place of envp:

```
#include <stdio.h>
#include <stdlib.h>

_CRTIMP extern char **_environ;

int main(int argc, const char *argv[]) {
  if (_putenv_s("MY_NEW_VAR", "new_value") != 0) {
    /* Handle error */
  }

  if (_environ != NULL) {
    for (size_t i = 0; _environ[i] != NULL; ++i) {
      puts(_environ[i]);
    }
  }

  return 0;
}
```

# 11.2.5 Compliant Solution

This compliant solution can reduce remediation time when a large amount of noncompliant envp code exists. It replaces

```
int main(int argc, char *argv[], char *envp[]) {
  /* ... */
}
```

with

```
#if defined (_POSIX_) || defined ( __USE_POSIX)
extern char **environ;
#define envp _environ
#elif defined(_WIN32)
_CRTIMP extern char **_environ;
#define envp _environ
#endif

int main(int argc, char *argv[]) {
  /* ... */
}
```

This compliant solution may need to be extended to support other implementations that support forms of the external variable environ.