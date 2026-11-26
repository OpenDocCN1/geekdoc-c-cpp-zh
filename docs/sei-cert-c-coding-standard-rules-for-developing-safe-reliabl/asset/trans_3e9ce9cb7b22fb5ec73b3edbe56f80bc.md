
最后，子条款 7.24.6.2，第 4 段 [ISO/IEC 9899:2011] 规定

> The `strerror` function returns a pointer to the string, the contents of which are locale-specific. The array pointed to shall not be modified by the program, but may be overwritten by a subsequent call to the `strerror` function.

修改 `strerror()` 返回的字符串是未定义行为。（参见未定义行为 184。）

### 11.1.1 不符合规范的代码示例 (getenv())

此不符合规范的代码示例通过将所有双引号 (") 替换为下划线 (_) 来修改 `getenv()` 返回的字符串：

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

### 11.1.2 符合规范的解决方案 (getenv()) (环境未修改)

如果程序员不打算修改环境，此符合规范的解决方案演示了如何修改返回值的副本：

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

### 11.1.3 符合规范的解决方案 (getenv()) (在 POSIX 中修改环境)

如果程序员的意图是修改环境，可以使用此符合规范的解决方案，它通过使用 POSIX setenv() 和 strdup() 函数将修改后的字符串保存回环境中：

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

### 11.1.4 不符合规范的代码示例 (localeconv())

在这个不符合规范的示例中，localeconv() 返回的对象被直接修改：

```c
#include <locale.h>
void f2(void) {
    struct lconv *conv = localeconv();
    if ('\0' == conv->decimal_point[0]) {
        conv->decimal_point = ".";
    }
}
```

### 11.1.5 符合规范的解决方案 (localeconv()) (副本)

此符合规范的解决方案修改 localeconv() 返回对象的副本：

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

### 11.1.6 风险评估

修改 getenv()、setlocale()、localeconv()、asctime() 或 strerror() 返回值所指向的对象是未定义行为。即使修改成功，修改后的对象也可能被对同一函数的后续调用覆盖。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ENV30-C | 低 | 可能 | 中等 | P4 | L3 |

### 11.1.7 相关指南

| | |
|---|---|
| ISO/IEC TS 17961:2013 | 修改 getenv、localeconv、setlocale 和 strerror 返回的字符串 [libmod] |

### 11.1.8 参考文献

| [IEEE Std 1003.1:2013] | XSH，系统接口，getenv<br>XSH，系统接口，setlocale<br>XSH，系统接口，localeconv |
| [ISO/IEC 9899:2011] | 7.11.1.1，“setlocale 函数”<br>7.11.2.1，“localeconv 函数”<br>7.22.4.6，“getenv 函数”<br>7.24.6.2，“strerror 函数” |

## 11.2 ENV31-C. 不要依赖可能使其失效的操作后的环境指针

某些实现提供一个不可移植的环境指针，在调用 `main()` 时有效，但可能被修改环境的操作使其失效。

C 标准，J.5.1 [ISO/IEC 9899:2011] 规定

> In a hosted environment, the main function receives a third argument, `char *envp[]`, that points to a null-terminated array of pointers to `char`, each of which points to a string that provides information about the environment for this execution of the program.

因此，在支持此常见扩展的托管环境下，可以通过修改后的 `main()` 形式访问环境：

```c
main(int argc, char *argv[], char *envp[]) { /* ... */ }
```

但是，通过任何方式修改环境可能导致环境内存被重新分配，结果是 `envp` 现在引用了一个错误的位置。例如，使用 GCC 4.8.1 编译并在 32 位 Intel GNU/Linux 机器上运行时，以下代码，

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

产生以下输出：

```
% ./envp-environ
environ: 0xbf8656ec
envp: 0xbf8656ec
--Added MY_NEW_VAR--
environ: 0x804a008
envp: 0xbf8656ec
```

从这些结果可以明显看出，环境因调用 setenv() 而被重新定位。外部变量 environ 被更新以引用当前环境；envp 参数则没有。

环境指针也可能因后续对 getenv() 的调用而失效。（有关详细信息，请参见 ENV34-C. 不要存储某些函数返回的指针。）

### 11.2.1 不符合规范的代码示例 (POSIX)

在调用 POSIX setenv() 函数或其他修改环境的函数后，envp 指针可能不再引用当前环境。可移植操作系统接口 (POSIX®)，基础规范，第 7 版 [IEEE Std 1003.1:2013]，

> Unanticipated results may occur if setenv() changes the external variable environ. In particular, if the optional envp argument to main() is present, it is not changed, and thus may point to an obsolete copy of the environment (as may any other copy of environ).

此不符合规范的代码示例在调用 setenv() 后访问 envp 指针：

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

因为 envp 可能不再指向当前环境，所以该程序具有未定义行为。

### 11.2.2 符合规范的解决方案 (POSIX)

当定义时，使用 environ 代替 envp：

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

### 11.2.3 不符合规范的代码示例 (Windows)

在调用 Windows _putenv_s() 函数或其他修改环境的函数后，envp 指针可能不再引用环境。

根据 Visual C++ 参考 [MSDN]

> The environment block passed to main and wmain is a “frozen” copy of the current environment. If you subsequently change the environment via a call to _putenv or _wputenv, the current environment (as returned by getenv / wgetenv and the _environ / _wenviron variable) will change, but the block pointed to by envp will not change.

此不符合规范的代码示例在调用 _putenv_s() 后访问 envp 指针：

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

因为 envp 不再指向当前环境，所以该程序具有未定义行为。
