
## 12 Signals (SIG)

### 12.1 SIG30-C. Call only asynchronous-safe functions within signal handlers

Call only asynchronous-safe functions within signal handlers. For strictly conforming programs, only the C standard library functions abort(), _Exit(), quick_exit(), and signal() can be safely called from within a signal handler.

The C Standard, 7.14.1.11, paragraph 5 [ISO/IEC 9899:2011], states that if the signal occurs other than as the result of calling the abort() or raise() function, the behavior is undefined if

> ...the signal handler calls any function in the standard library other than the abort function, the _Exit function, the quick_exit function, or the signal function with the first argument equal to the signal number corresponding to the signal that caused the invocation of the handler.

Implementations may define a list of additional asynchronous-safe functions. These functions can also be called within a signal handler. This restriction applies to library functions as well as application-defined functions.

According to the C Rationale, 7.14.1.1 [C99 Rationale 2003],

> When a signal occurs, the normal flow of control of a program is interrupted. If a signal occurs that is being trapped by a signal handler, that handler is invoked. When it is finished, execution continues at the point at which the signal occurred. This arrangement can cause problems if the signal handler invokes a library function that was being executed at the time of the signal.

In general, it is not safe to invoke I/O functions from within signal handlers. Programmers should ensure a function is included in the list of an implementation's asynchronous-safe functions for all implementations the code will run on before using them in signal handlers.

### 12.1.1 Noncompliant Code Example

In this noncompliant example, the C standard library functions fprintf() and free() are called from the signal handler via the function log_message(). Neither function is asynchronous-safe.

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

### 12.1.2 Compliant Solution

Signal handlers should be as concise as possible—ideally by unconditionally setting a flag and returning. This compliant solution sets a flag of type `volatile sig_atomic_t` and returns; the `log_message()` and `free()` functions are called directly from `main()`:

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

### 12.1.3 Noncompliant Code Example (longjmp())

Invoking the longjmp() function from within a signal handler can lead to undefined behavior if it results in the invocation of any non-asynchronous-safe functions. Consequently, neither longjmp() nor the POSIX siglongjmp() functions should ever be called from within a signal handler.

This noncompliant code example is similar to a vulnerability in an old version of Sendmail [VU #834865]. The intent is to execute code in a main() loop, which also logs some data. Upon receiving a SIGINT, the program transfers out of the loop, logs the error, and terminates.

However, an attacker can exploit this noncompliant code example by generating a SIGINT just before the second if statement in log_message(). The result is that longjmp() transfers control back to main(), where log_message() is called again. However, the first if statement would not be executed this time (because buf is not set to NULL as a result of the interrupt), and the program would write to the invalid memory location referenced by buf.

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

### 12.1.4 Compliant Solution

In this compliant solution, the call to longjmp() is removed; the signal handler sets an error flag instead:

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

### 12.1.5 Noncompliant Code Example (raise())

In this noncompliant code example, the int_handler() function is used to carry out tasks specific to SIGINT and then raises SIGTERM. However, there is a nested call to the raise() function, which is undefined behavior.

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

### 12.1.6 Compliant Solution

In this compliant solution, int_handler() invokes term_handler() instead of raising SIGTERM:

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

### 12.1.7 Implementation Details

### 12.1.7.1 POSIX

The following table from the POSIX standard [IEEE Std 1003.1:2013] defines a set of functions that are asynchronous-signal-safe. Applications may invoke these functions, without restriction, from a signal handler.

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
