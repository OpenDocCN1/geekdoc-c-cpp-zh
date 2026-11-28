This program calls the execvp() function to replace its code with the date program. If the code is stored in a file named exec1.c, then compiling it and executing it produces the following output:

```
ahoover@video> gcc -o exec1 exec1.c
ahoover@video> exec1
Ready to exec()...
Tue Jul 15 20:17:53 UTC 2008
ahoover@video>
```

The program outputs the line “Ready to exec() . . .” and after calling the execvp() function, replaces its code with the date program. Note that the line “... did it work” is not displayed, because at that point the code has been replaced. Instead, we see the output of executing “date -u”.

If the execvp() function is unable to find or execute the replacement code, then the function fails and the original code continues execution. This can be seen by changing a line of code in the above example, as follows:

```
strcpy(program,"find_a_date"); /* changed program */
```

Recompiling and executing this program produces the following output:

```
ahoover@video> gcc -o exec1 exec1.c
ahoover@video> exec1
Ready to exec()...
i=--1 ... did it work?
ahoover@video>
```

Because the program “find_a_date” could not be found, the execvp() function failed and the original code was continued.

There are several variations in the exec() family of functions, including execl(), execlp(), execle(), execv(), and execvp(). They all achieve the same effect but differ in how the replacement code and arguments are named or called.

# 7.3.4 wait()

The wait() system call suspends a process, waiting for a child process to finish. This allows some control of the synchronicity actions of parent and child processes. For example, consider the following code:

```
#include <stdio.h>
#include <unistd.h>
```