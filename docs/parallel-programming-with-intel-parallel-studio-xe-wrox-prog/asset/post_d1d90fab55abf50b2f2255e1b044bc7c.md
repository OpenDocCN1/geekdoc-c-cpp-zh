
## Replacing Annotations

Once you are satisfied with the results of the Suitability and Correctness Reports, the final step is to change the annotations in the source code to real parallel programming constructs. You can choose these from the family of parallel models that are supported by Parallel Composer, as discussed in Chapter 7, “Implementing Parallelism.” The process is not automatic; you are responsible for making the changes by hand and fixing the potential correctness issues identified in the report.

> You can find more details about Advisor in Chapter 10, “Parallel Advisor-Driven Design.”

## INTEL PARALLEL COMPOSER XE

Intel Parallel Composer XE contains the following:

- An optimizing C/C++ and Fortran compiler
- A collection of threading and optimization libraries
  - Threading Building Blocks (TBB)
  - Integrated Performance Primitives (IPP)
  - Math Kernel Library (MKL)
- Debugging tools
  - Parallel Debugger Extension (PDE) for Windows
  - Intel Debugger (IDB) for Linux

## Intel C/C++ Optimizing Compiler

The C/C++ is a direct replacement for the Microsoft compiler and the GNU GCC compiler, and is used to create optimized code. Together, the compiler and libraries support Intel’s family of parallel models, as mentioned in Chapter 1.

Table 2-2 lists some of the key features of the compiler (discussed in more detail in Chapter 4, “Producing Optimized Code,” Chapter 5, “Writing Secure Code,” and Chapter 7, “Implementing Parallelism”).

## TABLE 2-2: Key Features of Intel C/C++ Compiler

| OPTIMIZATION | DESCRIPTION |
|---|---|
| Automatic optimization | Optimizes an application for speed or size. Use the /O1 option to optimize for size, /O2 to optimize for speed, and /O3 for a more aggressive speed optimization. |
| Interprocedural optimization (IPO) | Performs cross-file optimization (sometimes referred to as _global optimization_). |
| Profile-guided optimization (PGO) | Initial run of the application drives compiler options. |
| Automatic vectorization | Converts calculations within loops to use SSE instructions. You often can achieve significant performance improvements with this option. |
| Floating-point performance | Controls the precision and speed of floating-point operations. For some applications, you can reduce the accuracy of the floating-point calculations (with compiler switches) to get faster results. |
| Intrinsic functions | Inserts SSE, data pre-fetching, and other optimized routines. |
| PARALLELIZATION | |
| Cilk Plus | Provides the easiest way to parallelize a program. |
| OpenMP | Provides support for OpenMP 3.0. |
| Automatic parallelization | Provides loop-centric automatic parallelism. |
| TOOLS AND REPORTING | |
| Guided auto-parallelization (GAP) | Advises on code changes required to satisfy auto-parallelization and auto-vectorization. |
| Optimization reports | Provides detailed reports on all stages of optimization. |
| Static Security analysis (SSA) | Checks for security issues that could compromise the application being developed. |

## Profile-Guided Optimization

In PGO, you create a set of statistics, or profiles, by running the actual application being developed, and then feeding this information back into the compilation stage of the program, using the profile to automatically influence the behavior of the compiler. You conduct PGO in three stages (see Figure 2-5):

1. Use the compiler option `/Qprof-gen` to build an instrumented version of an application. You use the instrumentation to capture runtime information about your application’s behavior.

2. Execute the instrumented application `my_app.exe`. As the program runs, the instrumentation produces a `.dyn` file that contains information on how the program executes.

It is important to use appropriate test data in stage 2. If the application behaves quite differently with different types of test data, it may be worth doing multiple runs of stage 2.

3. Use the compiler option `/Qprof-use`, which causes the compiler to use the `.dyn` file(s) to produce an optimized application.

Stage 1. An instrumented version of the application is built.

Stage 2. The instrumented application is run. This step can be repeated with different test data, producing multiple .dyn files.

Stage 3. An optimized version of the application is built.

![](img/6cf231bd95f5ddb5207149d4a602ff55_66_0.png)

FIGURE 2-5: The three stages of PGO

PGO improves application performance by:

- Reorganizing code layout
- Reducing instruction-cache problems
- Shrinking code size
- Reducing branch mispredictions

## Cilk Plus

Cilk Plus is an extension to C/C++ to support parallelism. Using just three new keywords, Cilk Plus is one of the easiest ways to add parallelism to a program. With Cilk Plus you express parallel intent, rather than parallel control.

Cilk Plus has the following key features:

- Keywords
- Reducers
- Array notations
- Elemental functions
- SIMD pragma

The Cilk Plus scheduler decides at run time whether to run the code in parallel. The scheduler automatically takes care of load balancing. You can influence the Cilk Plus program with the following keywords, environmental variable, and APIs:

- Keywords
  - cilk_spawn
  - cilk_sync
  - cilk_for
- Environment variable
  - CILK_NWORKERS
- APIs
  - __cilkrts_set_param("nworkers", "4")
  - __cilk_get_nworkers()
  - __cilkrts_get_total_workers()
  - __cilkrts_getworker_number()

When you run a Cilk Plus program, a number of workers are created — usually the same number as the number of cores on the host system. You can override the default number of workers by using the Cilk Plus API. You can also set the number of workers by using the environment variable CILK_NWORKERS.

Listing 2-1 shows an example of using cilk_spawn and cilk_sync. The program calculates the 40th value of the Fibonacci series.

![](img/6cf231bd95f5ddb5207149d4a602ff55_67_0.png)

```
LISTING 2-1: A simple Cilk program

#include <stdio.h>
#include <cilk/cilk.h>

long fibonacci(long n)
{
    long x, y;
    if (n < 2) return n;
    // find the n-1 number
    x = cilk_spawn fibonacci(n-1);
    // find the n-2 number
    y = fibonacci(n-2);
    // workers wait here until all have finished
    cilk_sync;
}

return (x*y);
}

int main()
{
    // work out the 40th value in fibonacci series
    long fib = fibonacci(40);
    // display the results
    printf("Fibonacci 50: %d\n",fib);
}
```

The lines following the cilk_spawn statement (that is, starting with y = .. ) up to the cilk_sync statement are known as the continuation. The cilk_spawn keyword gives permission to the run time to run fibonacci (n-1) in parallel with the continuation code. At run time, if a spare worker is available, the scheduler steals the continuation code from the first worker and assigns it to a second worker. At the same time, the first worker continues executing the call to fibonacci (n-2).

Cilk Plus reducers are used to prevent data races by using them in place of nonlocal variables. In Listing 2-2, the variable j, which was originally by an integer, has been changed into a reducer. This change prevents a data race from occurring. At run time, each worker is given its own view of the reducer.

![](img/6cf231bd95f5ddb5207149d4a602ff55_68_0.png)

## LISTING 2-2: An example of using a Cilk Plus reducer

```
#include <cilk/cilk.h>
#include <cilk/reducer_opadd.h>
#include <stdio.h>

int main()
{
    cilk::reducer_opadd<int> j;

    cilk_for(int i = 0; i < 100; i++)
    {
        j += i;
    }
    printf("J is %d",j.get_value());
}
```

The values of the individual views are combined back together when the parallel strands come back together. You retrieve the combined value in the printf statement by calling the reducer function get_value(). The operation used to combine the values is specific to the type of reducer that is being used. In this example the reducer type is a reducer_opadd, so the views are combined by adding the values together. Table 2-3 lists other available Cilk Plus reducers. You can also write your own reducers.
