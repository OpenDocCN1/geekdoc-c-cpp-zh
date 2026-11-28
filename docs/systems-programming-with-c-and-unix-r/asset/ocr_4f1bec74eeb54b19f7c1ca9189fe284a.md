```
#include <stdio.h>
#include <signal.h>

main()
{
    void f(int); /* prototype for signal handler function */
    int i;

    signal(SIGFPE, f); /* install the handler */
    for (i=3; i<3; i++)
        printf("%d\n",12/i);
}

void f(int signum)
{
    printf("You can't divide by zero!\n");
    exit(SIGFPE);
}
```

This code installs a signal handler for the SIGFPE signal. Whenever the program causes a floating point exception (a type of arithmetic error), then the function

# Table 7.2 Common signal names and IDs from the POSIX.1 standard.

| Name | ID | Usually used for ... |
|---|---|---|
| SIGHUP | 1 | hangup or death of controlling process |
| SIGINT | 2 | interrupt from keyboard |
| SIGQUIT | 3 | quit from keyboard |
| SIGILL | 4 | illegal instruction |
| SIGABRT | 6 | abort signal from abort() function |
| SIGFPE | 8 | floating point exception |
| SIGKILL | 9 | kill signal (cannot be ignored/trapped) |
| SIGUSR1 | 10 | user-defined signal 1 |
| SIGSEGV | 11 | invalid memory reference |
| SIGUSR2 | 12 | user-defined signal 2 |
| SIGPIPE | 13 | broken pipe: write to pipe with no readers |
| SIGALRM | 14 | timer signal from alarm() function |
| SIGTERM | 15 | termination signal |