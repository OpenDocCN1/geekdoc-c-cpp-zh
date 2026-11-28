f () will get executed. If this code is stored in a file named sig1.c, then compiling it and executing it produces the following output:

```
ahoover@video> gcc -o sig1 sig1.c
ahoover@video> sig1
-4
-6
-12
You can't divide by zero!
ahoover@video>
```

When the value of the variable i reaches zero, the program attempts to divide by zero, and a SIGFPE signal is generated. The program jumps to the f() signal handling function, and its code is executed. By tradition the exit() function should return the value of the signal indicating why the program terminated.

An application can also request that a signal be ignored. For example, consider the following code:

```
#include <stdio.h>
#include <signal.h>

main()
{
    signal(SIGINT,SIG_IGN); /* tell the O/S to ignore the signal */
    printf("I'm running ...\n");
    while (1)
    {
        printf("Still going ...\n");
        sleep(1);
    }
}
```

The second argument for signal() in this example is given the value SIG_IGN, which asks the O/S to ignore that signal. The SIGINT signal is normally generated when the user presses CTRL-C to terminate a program. If this code is stored in a file named sig2.c, then compiling it and executing it produces the following output:

```
ahoover@video> gcc -o sig2 sig2.c
ahoover@video> sig2
I'm running ...
Still going ...
[... CTRL-C ... nothing happens ...]
```