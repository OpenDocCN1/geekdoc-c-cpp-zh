

## 12.2.5 风险评估

在信号处理程序中访问或修改共享对象可能导致访问处于不一致状态的数据。Michal Zalewski 的论文“Delivering Signals for Fun and Profit” [Zalewski 2001] 提供了一些示例，说明违反此规则及其他信号处理规则可能导致的漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SIG31-C | 高 | 可能 | 高 | P9 | L2 |

## 12.2.6 相关指南

| ISO/IEC TS 17961:2013 | 在信号处理程序中访问共享对象 [acsig] |
| MITRE CWE | CWE-662, 不正确的同步 |

## 12.2.7 参考文献

| [C99 Rationale 2003] | 5.2.3，“信号和中断” |
| [ISO/IEC 9899:2011] | 子句 7.14.1.1，“signal 函数” |
| [Zalewski 2001] | |

## 12.3 SIG34-C. 不要在可中断的信号处理程序中调用 signal()

信号处理程序不应重新声明其处理自身信号的意愿。这在 _非持久性_ 平台上很常见——即，在接收到信号时，在调用绑定的信号处理程序之前，将该信号的处理程序重置为 SIG_DFL 的平台。在这些条件下调用 `signal()` 会产生竞争条件。（参见 SIG01-C. 了解有关信号处理程序持久性的实现特定细节。）

只有当信号处理程序不需要异步安全时（即，所有相关信号都被屏蔽，以便处理程序不会被中断），它才可以调用 `signal()`。

### 12.3.1 不符合规范的代码示例 (POSIX)

在非持久性平台上，此不符合规范的代码示例包含一个竞争窗口，从主机环境重置信号时开始，到处理程序调用 `signal()` 时结束。在此期间，发送到程序的第二个信号将触发默认信号行为，从而挫败了处理程序内部调用 `signal()` 以重新声明绑定所暗示的持久性行为。

如果环境是持久性的（即，在接收到信号时不重置处理程序），则从 `handler()` 函数内部调用 `signal()` 是多余的。

```
#include <signal.h>

void handler(int signum) {
    if (signal(signum, handler) == SIG_ERR) {
        /* Handle error */
    }
    /* Handle signal */
}

void func(void) {
    if (signal(SIGUSR1, handler) == SIG_ERR) {
        /* Handle error */
    }
}
```

### 12.3.2 符合规范的解决方案 (POSIX)

对于持久性平台，从信号处理程序内部调用 `signal()` 函数以重新声明绑定是不必要的，如本符合规范的解决方案所示：

```
#include <signal.h>

void handler(int signum) {
    /* Handle signal */
}

void func(void) {
    if (signal(SIGUSR1, handler) == SIG_ERR) {
        /* Handle error */
    }
}
```

### 12.3.3 符合规范的解决方案 (POSIX)

POSIX 定义了 `sigaction()` 函数，该函数以类似于 `signal()` 的方式将处理程序分配给信号，但允许调用者显式设置持久性。因此，可以使用 `sigaction()` 函数消除非持久性平台上的竞争窗口，如本符合规范的解决方案所示：

```
#include <signal.h>
#include <stddef.h>

void handler(int signum) {
  /* Handle signal */
}

void func(void) {
  struct sigaction act;
  act.sa_handler = handler;
  act.sa_flags = 0;
  if (sigemptyset(&act.sa_mask) != 0) {
    /* Handle error */
  }

  if (sigaction(SIGUSR1, &act, NULL) != 0) {
    /* Handle error */
  }
}
```

尽管此示例中的处理程序不调用 `signal()`，但它可以安全地这样做，因为信号已被屏蔽且处理程序不会被中断。如果同一处理程序安装用于多个信号，则必须在 `act.sa_mask` 中显式屏蔽这些信号，以确保处理程序不会被中断，因为系统仅屏蔽正在传递的信号。

POSIX 建议新应用程序应使用 `sigaction()` 而不是 `signal()`。`sigaction()` 函数未由 C 标准定义，并且在某些平台（包括 Windows）上不受支持。

### 12.3.4 符合规范的解决方案 (Windows)

在 Windows 平台上，没有安全的方法来实现持久性信号处理程序行为，不应尝试这样做。如果设计依赖于此行为且无法更改，则在完成适当的风险分析后，可能需要声明对此规则的偏差。

原因在于，如上所述，Windows 是非持久性平台。在调用当前处理程序函数之前，Windows 将同一信号下次出现时的处理程序重置为 SIG_DFL。如果处理程序调用 signal() 来重新安装自身，仍然存在竞争窗口。信号可能在处理程序开始和调用 signal() 之间发生，这将调用默认行为而不是所需的处理程序。

### 12.3.5 异常

SIG34-C-EX1: 对于具有持久性信号处理程序的实现，处理程序修改其自身信号的行为是安全的。行为修改包括忽略信号、重置为默认行为以及让不同的处理程序处理信号。处理程序重新声明其绑定也是安全的，但不必要。

以下代码示例将信号处理程序重置为系统的默认行为：

```
#include <signal.h>

void handler(int signum) {
#if !defined(_WIN32)
    if (signal(signum, SIG_DFL) == SIG_ERR) {
        /* Handle error */
    }
#endif
    /* Handle signal */
}

void func(void) {
    if (signal(SIGUSR1, handler) == SIG_ERR) {
        /* Handle error */
    }
}
```

### 12.3.6 风险评估

在非持久性平台上，快速连续的两个信号可能触发竞争条件，导致信号的默认行为，尽管处理程序试图覆盖它。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SIG34-C | 低 | 不太可能 | 低 | P3 | L3 |

### 12.3.7 相关指南

| CERT C 安全编码标准 | SIG01-C. 了解有关信号处理程序持久性的实现特定细节 |
| ISO/IEC TS 17961:2013 | 从可中断的信号处理程序调用 signal (sigcall) |
| MITRE CWE | CWE-479. 信号处理程序使用非可重入函数 |

## 12.4 SIG35-C. 不要从计算异常信号处理程序返回

根据 C 标准 7.14.1.1 [ISO/IEC 9899:2011]，如果信号处理程序因计算异常而进入（即，其参数值为 SIGFPE、SIGILL、SIGSEGV 或任何其他与该异常对应的实现定义值）并返回，则行为是未定义的。（参见未定义行为 130。）

可移植操作系统接口 (POSIX®) 基础规范，第 7 版 [IEEE Std 1003.1:2013]，将 SIGBUS 添加到计算异常信号处理程序列表中：

> 对于未由 kill()、sigqueue() 或 raise() 生成的 SIGBUS、SIGFPE、SIGILL 或 SIGSEGV 信号，进程在从信号捕获函数正常返回后，其行为是未定义的。

无论信号是如何生成的，都不要从 SIGFPE、SIGILL、SIGSEGV 或任何其他与计算异常对应的实现定义值（例如 POSIX 系统上的 SIGBUS）返回。

### 12.4.1 不符合规范的代码示例

在此不符合规范的代码示例中，如果 denom 等于 0，除法操作具有未定义的行为，并可能导致程序收到 SIGFPE 信号。（参见 INT33-C. 确保除法和取余操作不会导致除以零错误。）

```
#include <errno.h>
#include <limits.h>
#include <signal.h>
#include <stdlib.h>

volatile sig_atomic_t denom;

void sighandle(int s) {
/* Fix the offending volatile */
/* (denom == 0) */
denom = 1;
}

int main(int argc, char *argv[]) {
if (argc < 2) {
return 0;
}

char *end = NULL;
long temp = strtol(argv[1], &end, 10);

if (end == argv[1] || 0 != *end ||
( (LONG_MIN == temp || LONG_MAX == temp) && errno == ERANGE) )
{
/* Handle error */
}
denom = (sig_atomic_t)temp;
signal(SIGFPE, sighandle);
long result = 100 / (long)denom;
return 0;
}
```

在某些实现中编译时，如果输入为 0，此不符合规范的代码示例将无限循环。它说明，即使 SIGFPE 处理程序试图在遵守所有其他信号处理规则的同时修复错误条件，程序仍然表现不符合预期。

### 12.4.2 符合规范的解决方案

安全退出 SIGFPE、SIGILL 或 SIGSEGV 处理程序的唯一可移植方式是调用 abort()、quick_exit() 或 _Exit()。在 SIGFPE 的情况下，默认操作是异常终止，因此不需要用户定义的处理程序：

```
#include <errno.h>
#include <limits.h>
#include <signal.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
if (argc < 2) {
return 0;
}
char *end = NULL;
long denom = strtol(argv[1], &end, 10);
if (end == argv[1] || *end != '\0' ||
(LONG_MIN == denom || LONG_MAX == denom) && errno ==
ERANGE) {
/* Handle error */
}
long result = 100 / denom;
return 0;
}
```

