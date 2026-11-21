![](bbox=[0.32, 0.1, 0.72, 0.26])

FIGURE 3.1 An example of the concurrent execution of multiple processes by (a) a single CPU and (b) multiple CPUs. (b) A program running as two processes, A0 and A1.

down the execution of a process by directly reducing the CPU time given to it and by indirectly diluting the available CPU time with the frequent execution of the OS/task switcher (also known as the “dispatcher”).

In order for a program to get a bigger share of computational time (bar scheduling directives that affect a program’s priority, it has to be broken up into multiple processes. The same is true if the execution platform has more than one core. Such an example is shown in Fig. 3.1(b). The mechanism that was originally used for creating or “spawning” multiple processes was the fork call. An example is shown below:

# Listing 3.1: Skeleton for “forking” a process.

```
// File : fork.cpp
#include <cstdlib>
#include <iostream>
#include <unistd.h>

using namespace std;

int main (int argc, char **argv)
{
    pid_t childID;

    childID = fork ();
    if (childID == 0)
    {
        cout << "This is the child process\n";
    }
    else
    {
        cout << "This is the parent process\n";
    }

    return 0;
}
```