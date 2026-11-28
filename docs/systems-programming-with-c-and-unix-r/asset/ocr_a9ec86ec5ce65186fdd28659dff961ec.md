# 6.1 • Program Building

After a program is written, it must be built into an executable so that it can be run. Building a program consists of a series of steps. At each step, the code is transformed to produce an intermediate form. Intermediate forms include pre-processed, assembly code, object code, and libraries. Understanding these steps and the intermediate forms is important for several reasons. Each offers different strategies for saving programming time or maximizing system resources. For example, the preprocessing step provides macros for repetitive string substitution; the assembly step provides a programmer with named memory locations; and the linking step provides a way to reuse existing executable code in multiple programs. The intermediate forms can be retained between program builds to speed up subsequent rebuilds. Errors in the program can be uncovered at each program building step. This section goes through the program building process and discusses each step.

# 6.1.1 Object Code and Linking

Figure 6.1 presents a diagram of the basic steps in program building. The steps of compiling and linking transform a source code file into an executable file. Source code is the C program as written by the programmer. For example, assume the following code has been written:

```
#include <stdio.h>

int OurSquareRoot(int n)
{
    if (n == 4)
    return(2);
    else
    {
    printf("I cannot compute the square root of %d\n", n);
    return(-1);
    }
}
```

![](bbox=[0.27, 0.83, 0.86, 0.89])

Figure 6.1 The basic steps in building a program.