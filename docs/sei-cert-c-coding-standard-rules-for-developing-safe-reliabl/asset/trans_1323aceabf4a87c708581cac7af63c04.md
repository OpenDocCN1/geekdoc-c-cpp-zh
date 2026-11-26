

| cfgetispeed() | getgroups() | recvfrom() | symlink() |
| --- | --- | --- | --- |
| cfgetospeed() | getpeername() | recvmsg() | tcdrain() |
| cfsetispeed() | getpgid() | rename() | tcflow() |
| cfsetospeed() | getpid() | renameat() | tcflush() |
| chdir() | getppid() | rmdir() | tcgetattr() |
| chmod() | getsockname() | select() | tcgetpgrp() |
| chown() | getsockopt() | sem_post() | tcsendbreak() |
| clock_gettime() | getuid() | send() | tcsetattr() |
| close() | kill() | sendmsg() | tcsetpgrp() |
| connect() | link() | sendto() | time() |
| creat() | linkat() | setgid() | timer_getoverrun() |
| dup() | listen() | setpgid() | timer_gettime() |
| dup2() | lseek() | setsid() | timer_settime() |
| execl() | lstat() | setsockopt() | times() |
| execle() | mkdir() | setuid() | umask() |
| execv() | mkdir() | shutdown() | uname() |
| execve() | mkfifo() | sigaction() | unlink() |
| faccessat() | mkfifoat() | sigaddset() | unlinkat() |
| fchdir() | mknod() | sigdelset() | utime() |
| fchmod() | mknodat() | sigemptyset() | utimensat() |
| fchmodat() | open() | sigfillset() | utimes() |
| fchown() | openat() | sigismember() | wait() |
| fchownat() | pause() | signal() | waitpid() |
| fcntl() | pipe() | sigpause() | write() |
| fdatasync() | poll() | sigpending() |

本表中未列出的所有函数在信号方面均被视为不安全。在存在信号的情况下，所有 POSIX 函数在从信号处理程序调用或被信号处理程序中断时，均按定义行为，唯一例外是：当信号中断一个不安全的函数，且信号处理程序调用一个不安全的函数时，行为未定义。

C 标准，7.14.1.1，第 4 段 [ISO/IEC 9899:2011] 规定

> > 如果信号是由于调用 abort 或 raise 函数而发生的，信号处理程序不得调用 raise 函数。

但是，在 signal() 的描述中，POSIX [IEEE Std 1003.1:2013] 规定

> 此限制不适用于 POSIX 应用程序，因为 POSIX.1-2008 要求 raise() 是异步信号安全的。

另请参见未定义行为 131。

### 12.1.7.2 OpenBSD

OpenBSD signal() 手册页列出了在 OpenBSD 中是异步安全的但“可能在其他系统上不是”的一些其他函数 [OpenBSD]，包括 snprintf()、vsnprintf() 和 syslog_r()，但仅当 syslog_data 结构体作为局部变量初始化时才适用。

## 12.1.8 风险评估

在信号处理程序中调用非异步安全的函数是未定义行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SIG30-C | 高 | 可能 | 中等 | P18 | L1 |

### 12.1.8.1 相关漏洞

有关因不当信号处理导致的软件漏洞概述，请参见 Michal Zalewski 的论文《以娱乐和盈利为目的传递信号》[Zalewski 2001]。

CERT 漏洞通告 VU #834865，“Sendmail 信号 I/O 竞争条件”，描述了因违反此规则而导致的漏洞。另一个著名案例是在信号处理程序中使用 longjmp() 函数导致严重漏洞的是 wu-ftpd 2.4 [Greenman 1997]。在一个信号处理程序中，有效用户 ID 被设置为 0。如果第二个信号中断第一个信号，则会调用 longjmp()，将程序返回到主线程，但不会降低用户的特权。这些提升的特权可用于进一步利用。

## 12.1.9 相关指南

| ISO/IEC TS 17961:2013 | 在信号处理程序中调用 C 标准库中除 abort()、_Exit() 和 signal() 之外的函数 [asyncsig] |
| :--- | :--- |
| MITRE CWE | CWE-479，信号处理程序使用非可重入函数 |

## 12.1.10 参考文献

| 参考文献 | 描述 |
| :--- | :--- |
| [C99 Rationale 2003] | 小节 5.2.3，“信号和中断” 小节 7.14.1.1，“signal 函数” |
| [Dowd 2006] | 第 13 章，“同步和状态” |
| [Greenman 1997] | |
| [IEEE Std 1003.1:2013] | XSH，系统接口，longjmp<br>XSH，系统接口，raise |
| [ISO/IEC 9899:2011] | 7.14.1.1，“signal 函数” |
| [OpenBSD] | signal() 手册页 |
| [VU #834865] | |
| [Zalewski 2001] | “以娱乐和盈利为目的传递信号” |

## 12.2 SIG31-C. 不要在信号处理程序中访问共享对象

在信号处理程序中访问或修改共享对象可能导致竞争条件，从而使数据处于不一致状态。此规则的两个例外（C 标准，5.1.2.3，第 5 段）是能够读取和写入无锁原子对象以及 volatile sig_atomic_t 类型的变量。从信号处理程序访问任何其他类型的对象都是未定义行为。（另请参见未定义行为 131。）

volatile 关键字的必要性在 DCL22-C 中有描述。对无法缓存的数据使用 volatile。

sig_atomic_t 类型是一种整数类型，即使在存在异步中断的情况下，也可以作为原子实体访问该对象。sig_atomic_t 的类型由实现定义，尽管它提供了一些保证。从 SIG_ATOMIC_MIN 到 SIG_ATOMIC_MAX（包含）的整数值可以安全地存储到该类型的变量中。此外，当 sig_atomic_t 是有符号整数类型时，SIG_ATOMIC_MIN 不得大于 -127，SIG_ATOMIC_MAX 不得小于 127。否则，SIG_ATOMIC_MIN 必须是 0，SIG_ATOMIC_MAX 不得小于 255。宏 SIG_ATOMIC_MIN 和 SIG_ATOMIC_MAX 在头文件 <stdint.h> 中定义。

根据 C99 理由文档 [C99 Rationale 2003]，除了调用有限的规定库函数集之外，

> C89 委员会得出结论，严格符合标准的程序在信号处理程序中能做的几乎只有向一个可不间断写入的 volatile 静态变量赋值，并及时返回。

然而，该问题在 2008 年 4 月的 ISO/IEC WG14 会议上进行了讨论，与会者一致认为，从 volatile sig_atomic_t 变量读取值不会导致任何已知实现出错，并且委员会的原始意图是读取和写入 volatile sig_atomic_t 类型的变量都应严格符合标准。

信号处理程序还可以调用少数几个函数，包括 abort()。（有关更多信息，请参见 SIG30-C. 在信号处理程序中仅调用异步安全的函数。）

### 12.2.1 不符合要求的代码示例

在此不符合要求的代码示例中，err_msg 被更新以指示已传递 SIGINT 信号。err_msg 变量是字符指针，而不是 volatile sig_atomic_t 类型的变量。

```
#include <signal.h>
#include <stdlib.h>
#include <string.h>

enum { MAX_MSG_SIZE = 24 };

char *err_msg;

void handler(int signum) {
    strcpy(err_msg, "SIGINT encountered.");
}

int main(void) {
    signal(SIGINT, handler);

    err_msg = (char *)malloc(MAX_MSG_SIZE);
    if (err_msg == NULL) {
        /* Handle error */
    }

    strcpy(err_msg, "No errors yet.");
    /* Main code loop */
    return 0;
}
```

### 12.2.2 符合要求的解决方案（写入 volatile sig_atomic_t）

为实现最大可移植性，信号处理程序应仅无条件地设置 volatile sig_atomic_t 类型的变量并返回，如本符合要求的解决方案所示：

```
#include <signal.h>
#include <stdio.h>
#include <string.h>

enum { MAX_MSG_SIZE = 24 };
volatile sig_atomic_t e_flag = 0;

void handler(int signum) {
    e_flag = 1;
}

int main(void) {
    char *err_msg = (char *)malloc(MAX_MSG_SIZE);
    if (err_msg == NULL) {
        /* Handle error */
    }

    signal(SIGINT, handler);
    strcpy(err_msg, "No errors yet.");

    /* Main code loop */
    if (e_flag) {
        strcpy(err_msg, "SIGINT received.");
    }

    return 0;
}
```

### 12.2.3 符合要求的解决方案（无锁原子访问）

信号处理程序可以引用具有静态或线程存储期且为无锁原子对象的对象，如本符合要求的解决方案所示：

```
#include <signal.h>
#include <stdint.h>
#include <string.h>
#include <stdatomic.h>

#if !defined __STDC_NO_ATOMICS__
#error "Atomics are not supported"
#elif ATOMIC_INT_LOCK_FREE == 0
#error "int is never lock-free"
#endif

atomic_int e_flag = ATOMIC_VAR_INIT(0);

void handler(int signum) {
  e_flag = 1;
}

int main(void) {
  enum { MAX_MSG_SIZE = 24 };
  char err_msg[MAX_MSG_SIZE];

  if (ATOMIC_INT_LOCK_FREE == 1) {
    if (!atomic_is_lock_free(&e_flag)) {
      return EXIT_FAILURE;
    }
  }
#endif

  if (signal(SIGINT, handler) == SIG_ERR) {
    return EXIT_FAILURE;
  }

  strcpy(err_msg, "No errors yet.");
  /* Main loop */
  if (e_flag) {
    strcpy(err_msg, "SIGINT received.");
  }
  return EXIT_SUCCESS;
}
```

### 12.2.4 异常

SIG31-C-EX1：C 标准，7.14.1.1 第 5 段 [ISO/IEC 9899:2011]，对 errno 进行了特殊例外处理，当对 signal() 函数的有效调用导致 SIG_ERR 返回时，允许 errno 取不确定值。（另请参见 ERR32-C. 不要依赖 errno 的不确定值。）

