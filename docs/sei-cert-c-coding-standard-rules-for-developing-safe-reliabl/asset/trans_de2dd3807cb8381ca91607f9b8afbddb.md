

## 13.2.3 不符合规范的代码示例 (POSIX)

POSIX 对应用程序在信号处理程序中可以执行的操作限制比 C 语言少。它有一长串可以调用的异步安全函数。（参见 SIG30-C. 仅在信号处理程序中调用异步安全函数。）其中许多函数在出错时会设置 errno，这可能导致在失败函数调用与随后检查 errno 之间执行信号处理程序。因此，检查到的值不是该函数设置的值，而是信号处理程序中函数调用设置的值。POSIX 应用程序可以通过确保包含可能更改 errno 的代码的信号处理程序在进入时始终保存 errno 的值并在返回前恢复它来避免此问题。

此不符合规范代码示例中的信号处理程序会更改 errno 的值。因此，如果在失败函数调用与随后检查 errno 之间执行，它可能导致错误处理不正确：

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

## 13.2.4 符合规范的解决方案 (POSIX)

此符合规范的解决方案在信号处理程序中保存和恢复 errno 的值：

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

## 13.2.5 风险评估

引用不确定的 errno 值是未定义行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR32-C | 低 | 不太可能 | 低 | P3 | L3 |

## 13.2.6 相关指南

| CERT C 安全编码标准 | SIG30-C. 仅在信号处理程序中调用异步安全函数 |
| | SIG31-C. 不要在信号处理程序中访问共享对象 |

## 13.2.7 参考文献

| [ISO/IEC 9899:2011] | 子条款 7.14.1.1，“signal 函数” |

## 13.3 ERR33-C. 检测并处理标准库错误

大多数标准库函数（包括 I/O 函数和内存分配函数）返回一个有效值或指示错误的正确返回类型的值（例如，-1 或空指针）。假设对这些函数的所有调用都会成功，并且不检查返回值以指示错误是一种危险的做法，当发生错误时可能导致意外或未定义的行为。程序必须根据错误处理策略检测并适当处理所有错误，这一点至关重要，如 ERR00-C. 采用并实施一致且全面的错误处理策略中所述。

下表列出的每个标准库函数的成功完成或失败，应通过将函数的返回值与“错误返回”列中列出的值进行比较，或通过调用脚注中提到的库函数之一来确定。

### 标准库函数

| 函数 | 成功返回 | 错误返回 |
|---|---|---|
| aligned_alloc() | 指向空间的指针 | NULL |
| asctime_s() | 0 | 非零 |
| at_quick_exit() | 0 | 非零 |
| atexit() | 0 | 非零 |
| bsearch() | 指向匹配元素的指针 | NULL |
| bsearch_s() | 指向匹配元素的指针 | NULL |
| btowc() | 转换的宽字符 | WEOF |
| c16rtomb() | 字节数 | (size_t)(-1) |
| c32rtomb() | 字节数 | (size_t)(-1) |
| calloc() | 指向空间的指针 | NULL |
| clock() | 处理器时间 | (clock_t)(-1) |
| cnd_broadcast() | thrd_success | thrd_error |
| cnd_init() | thrd_success | thrd_nomem 或 thrd_error |
| cnd_signal() | thrd_success | thrd_error |
| cnd_timedwait() | thrd_success | thrd_timedout 或 thrd_error |
| cnd_wait() | thrd_success | thrd_error |
| ctime_s() | 0 | 非零 |
| fclose() | 0 | EOF（负值） |
| fflush() | 0 | EOF（负值） |
| `fgetc()` | 读取的字符 | EOF⁵ |
| `fgetpos()` | 0 | 非零，errno > 0 |
| `fgets()` | 指向字符串的指针 | NULL |
| `fgetwc()` | 读取的宽字符 | WEOF⁵ |
| `fopen()` | 指向流的指针 | NULL |
| `fopen_s()` | 0 | 非零 |
| `fprintf()` | 字符数（非负） | 负值 |
| `fprintf_s()` | 字符数（非负） | 负值 |
| `fputc()` | 写入的字符 | EOF⁷ |
| `fputs()` | 非负 | EOF（负值） |
| `fputwc()` | 写入的宽字符 | WEOF |
| `fputws()` | 非负 | EOF（负值） |
| `fread()` | 读取的元素数 | 读取的元素数 |
| `freopen()` | 指向流的指针 | NULL |
| `freopen_s()` | 0 | 非零 |
| `fscanf()` | 转换次数（非负） | EOF（负值） |
| `fscanf_s()` | 转换次数（非负） | EOF（负值） |
| `fseek()` | 0 | 非零 |
| `fsetpos()` | 0 | 非零，errno > 0 |
| `ftell()` | 文件位置 | -1L，errno > 0 |
| `fwprintf()` | 宽字符数（非负） | 负值 |
| `fwprintf_s()` | 宽字符数（非负） | 负值 |
| `fwrite()` | 写入的元素数 | 写入的元素数 |
| `fwscanf()` | 转换次数（非负） | EOF（负值） |
| `fwscanf_s()` | 转换次数（非负） | EOF（负值） |
| `getc()` | 读取的字符 | EOF⁵ |
| getchar() | 读取的字符 | EOF |
| getenv() | 指向字符串的指针 | NULL |
| getenv_s() | 指向字符串的指针 | NULL |
| gets_s() | 指向字符串的指针 | NULL |
| getwc() | 读取的宽字符 | WEOF |
| getwchar() | 读取的宽字符 | WEOF |
| gmtime() | 指向分解时间的指针 | NULL |
| gmtime_s() | 指向分解时间的指针 | NULL |
| localtime() | 指向分解时间的指针 | NULL |
| localtime_s() | 指向分解时间的指针 | NULL |
| malloc() | 指向空间的指针 | NULL |
| mblen(), s != NULL | 字节数 | -1 |
| mbrlen(), s != NULL | 字节数或状态 | (size_t)(-1) |
| mbrtoc16() | 字节数或状态 | (size_t)(-1)，errno == EILSEQ |
| mbrtoc32() | 字节数或状态 | (size_t)(-1)，errno == EILSEQ |
| mbrtowc(), s != NULL | 字节数或状态 | (size_t)(-1)，errno == EILSEQ |
| mbsrtowcs() | 非空元素数 | (size_t)(-1)，errno == EILSEQ |
| mbsrtowcs_s() | 0 | 非零 |
| mbstowcs() | 非空元素数 | (size_t)(-1) |
| mbstowcs_s() | 0 | 非零 |
| mbtowc(), s != NULL | 字节数 | -1 |
| memchr() | 指向定位字符的指针 | NULL |
| mktime() | 日历时间 | (time_t)(-1) |
| mtx_init() | thrd_success | thrd_error |
| mtx_lock() | thrd_success | thrd_error |
| mtx_timedlock() | thrd_success | thrd_timedout 或 thrd_error |
| mtx_trylock() | thrd_success | thrd_busy 或 thrd_error |
| mtx_unlock() | thrd_success | thrd_error |
| printf_s() | 字符数（非负） | 负值 |
| putc() | 写入的字符 | EOF⁷ |
| putwc() | 写入的宽字符 | WEOF |
| raise() | 0 | 非零 |
| realloc() | 指向空间的指针 | NULL |
| remove() | 0 | 非零 |
| rename() | 0 | 非零 |
| setlocale() | 指向字符串的指针 | NULL |
| setvbuf() | 0 | 非零 |
| scanf() | 转换次数（非负） | EOF（负值） |
| scanf_s() | 转换次数（非负） | EOF（负值） |
| signal() | 指向前一个函数的指针 | SIG_ERR，errno > 0 |
| snprintf() | 将要写入的字符数（非负） | 负值 |
| snprintf_s() | 将要写入的字符数（非负） | 负值 |
| sprintf() | 写入的非空字符数 | 负值 |
| sprintf_s() | 写入的非空字符数 | 负值 |
| sscanf() | 转换次数（非负） | EOF（负值） |
| sscanf_s() | 转换次数（非负） | EOF（负值） |
| strchr() | 指向定位字符的指针 | NULL |
| strerror_s() | 0 | 非零 |
| strftime() | 非空字符数 | 0 |
| strpbrk() | 指向定位字符的指针 | NULL |
| strrchr() | 指向定位字符的指针 | NULL |
| strstr() | 指向定位字符串的指针 | NULL |
| strtod() | 转换值 | 0，errno == ERANGE |
| strtof() | 转换值 | 0，errno == ERANGE |
| strtoimax() | 转换值 | INTMAX_MAX 或 INTMAX_MIN，errno == ERANGE |
| strtok() | 指向标记首字符的指针 | NULL |

⁶ 通过调用 ferror() 和 feof()
⁷ 通过调用 ferror()

