

## 12 信号 (SIG)

### 12.1 SIG30-C. 仅在信号处理程序中调用异步安全函数

仅在信号处理程序中调用异步安全函数。对于严格符合标准的程序，只有 C 标准库函数 abort()、_Exit()、quick_exit() 和 signal() 可以安全地从信号处理程序中调用。

《C 标准》7.14.1.11 第 5 段 [ISO/IEC 9899:2011] 规定，如果信号不是由调用 abort() 或 raise() 函数引起的，那么如果

> ...信号处理程序调用标准库中的任何函数（除了 abort 函数、_Exit 函数、quick_exit 函数，或第一个参数等于导致调用处理程序的信号对应的信号编号的 signal 函数），则行为是未定义的。

实现可以定义一组额外的异步安全函数列表。这些函数也可以在信号处理程序中调用。此限制既适用于库函数，也适用于应用程序定义的函数。

根据 C 理由文档 7.14.1.1 [C99 理由文档 2003]，

> 当信号发生时，程序的正常控制流会被中断。如果发生由信号处理程序捕获的信号，则会调用该处理程序。处理程序完成后，执行将在信号发生的点继续。如果信号处理程序调用了在信号发生时正在执行的库函数，这种安排可能会导致问题。

一般来说，从信号处理程序中调用 I/O 函数是不安全的。程序员应确保在信号处理程序中使用函数之前，该函数已包含在代码将运行的所有实现的异步安全函数列表中。

### 12.1.1 不符合规范的代码示例

在这个不符合规范的示例中，C 标准库函数 fprintf() 和 free() 通过函数 log_message() 从信号处理程序中调用。这两个函数都不是异步安全的。

```
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>

enum { MAXLINE = 1024 };
char *info = NULL;

void log_message(void) {
    fputs(info, stderr);
}

void handler(int signum) {
    log_message();
    free(info);
    info = NULL;
}

int main(void) {
    if (signal(SIGINT, handler) == SIG_ERR) {
        /* Handle Error */
    }
    info = (char *)malloc(MAXLINE);
    if (info == NULL) {
        /* Handle Error */
    }

    while (1) {
        /* Main loop program code */

        log_message();
        /* More program code */
    }
    return 0;
}
```

### 12.1.2 符合规范的解决方案

信号处理程序应尽可能简洁——理想情况下是无条件地设置一个标志并返回。这个符合规范的解决方案设置了类型为 `volatile sig_atomic_t` 的标志并返回；`log_message()` 和 `free()` 函数直接从 `main()` 中调用：

```
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>

enum { MAXLINE = 1024 };
volatile sig_atomic_t eflag = 0;
char *info = NULL;

void log_message(void) {
    fputs(info, stderr);
}

void handler(int signum) {
    eflag = 1;
}

int main(void) {
    if (signal(SIGINT, handler) == SIG_ERR) {
        /* Handle error */
    }

    info = (char *)malloc(MAXLINE);
    if (info == NULL) {
        /* Handle error */
    }

    while (!eflag) {
        /* Main loop program code */

        log_message();

        /* More program code */
    }

    log_message();
    free(info);
    info = NULL;

    return 0;
}
```

### 12.1.3 不符合规范的代码示例 (longjmp())

从信号处理程序中调用 longjmp() 函数可能会导致未定义的行为，如果这会导致调用任何非异步安全函数。因此，longjmp() 和 POSIX siglongjmp() 函数都绝不应该从信号处理程序中调用。

这个不符合规范的代码示例类似于旧版 Sendmail 中的一个漏洞 [VU #834865]。其意图是在 main() 循环中执行代码，该循环还会记录一些数据。在接收到 SIGINT 时，程序会跳出循环，记录错误并终止。

然而，攻击者可以通过在 log_message() 中的第二个 if 语句之前生成一个 SIGINT 来利用这个不符合规范的代码示例。结果是 longjmp() 将控制权转移回 main()，其中再次调用 log_message()。但是，这次不会执行第一个 if 语句（因为 buf 由于中断而未被设置为 NULL），程序将向 buf 引用的无效内存位置写入数据。

```
#include <setjmp.h>
#include <signal.h>
#include <stdlib.h>

enum { MAXLINE = 1024 };
static jmp_buf env;

void handler(int signum) {
    longjmp(env, 1);
}

void log_message(char *info1, char *info2) {
    static char *buf = NULL;
    static size_t bufsize;
    char buf0[MAXLINE];

    if (buf == NULL) {
        buf = buf0;
        bufsize = sizeof(buf0);
    }

    /*
     * Try to fit a message into buf, else reallocate
     * it on the heap and then log the message.
     */

    /* Program is vulnerable if SIGINT is raised here */
    if (buf == buf0) {
        buf = NULL;
    }
}

int main(void) {
    if (signal(SIGINT, handler) == SIG_ERR) {
        /* Handle error */
    }

    char *info1;
    char *info2;

    /* info1 and info2 are set by user input here */

    if (setjmp(env) == 0) {
        while (1) {
            /* Main loop program code */
            log_message(info1, info2);
            /* More program code */
        }
    } else {
        log_message(info1, info2);
    }

    return 0;
}
```

### 12.1.4 符合规范的解决方案

在这个符合规范的解决方案中，删除了对 longjmp() 的调用；信号处理程序改为设置一个错误标志：

```
#include <signal.h>
#include <stdio.h>

enum { MAXLINE = 1024 };
volatile sig_atomic_t eflag = 0;

void handler(int signum) {
    eflag = 1;
}

void log_message(char *info1, char *info2) {
    static char *buf = NULL;
    static size_t bufsize;
    char buf0[MAXLINE];

    if (buf == NULL) {
        buf = buf0;
        bufsize = sizeof(buf0);
    }

    /*
     * Try to fit a message into buf, else reallocate
     * it on the heap and then log the message.
     */
    if (buf == buf0) {
        buf = NULL;
    }
}

int main(void) {
    if (signal(SIGINT, handler) == SIG_ERR) {
        /* Handle error */
    }

    char *info1;
    char *info2;

    /* info1 and info2 are set by user input here */

    while (!eflag) {
        /* Main loop program code */
        log_message(info1, info2);
        /* More program code */
    }

    log_message(info1, info2);

    return 0;
}
```

### 12.1.5 不符合规范的代码示例 (raise())

在这个不符合规范的代码示例中，int_handler() 函数用于执行特定于 SIGINT 的任务，然后引发 SIGTERM。但是，存在对 raise() 函数的嵌套调用，这是未定义的行为。

```
#include <signal.h>
#include <stdlib.h>

void term_handler(int signum) {
    /* SIGTERM handler */
}

void int_handler(int signum) {
    /* SIGINT handler */
    if (raise(SIGTERM) != 0) {
        /* Handle error */
    }
}

int main(void) {
    if (signal(SIGTERM, term_handler) == SIG_ERR) {
        /* Handle error */
    }
    if (signal(SIGINT, int_handler) == SIG_ERR) {
        /* Handle error */
    }

    /* Program code */
    if (raise(SIGINT) != 0) {
        /* Handle error */
    }
    /* More code */
    return EXIT_SUCCESS;
}
```

### 12.1.6 符合规范的解决方案

在这个符合规范的解决方案中，int_handler() 调用 term_handler() 而不是引发 SIGTERM：

```
#include <signal.h>
#include <stdlib.h>

void term_handler(int signum) {
    /* SIGTERM handler */
}

void int_handler(int signum) {
    /* SIGINT handler */
    /* Pass control to the SIGTERM handler */
    term_handler(SIGTERM);
}

int main(void) {
    if (signal(SIGTERM, term_handler) == SIG_ERR) {
        /* Handle error */
    }
    if (signal(SIGINT, int_handler) == SIG_ERR) {
        /* Handle error */
    }

    /* Program code */
    if (raise(SIGINT) != 0) {
        /* Handle error */
    }
    /* More code */

    return EXIT_SUCCESS;
}
```

### 12.1.7 实现细节

### 12.1.7.1 POSIX

POSIX 标准 [IEEE Std 1003.1:2013] 中的以下表格定义了一组异步信号安全的函数。应用程序可以从信号处理程序中无限制地调用这些函数。

| _Exit() | fexecve() | posix_trace_event() | sigprocmask() |
|---|---|---|---|
| _exit() | fork() | pselect() | sigqueue() |
| abort() | fstat() | pthread_kill() | sigset() |
| accept() | fstatat() | pthread_self() | sigsuspend() |
| access() | fsync() | pthread_sigmask() | sleep() |
| aio_error() | ftruncate() | raise() | sockatmark() |
| aio_return() | futimens() | read() | socket() |
| aio_suspend() | getegid() | readlink() | socketpair() |
| alarm() | geteuid() | readlinkat() | stat() |
| bind() | getgid() | recv() | symlink() |

