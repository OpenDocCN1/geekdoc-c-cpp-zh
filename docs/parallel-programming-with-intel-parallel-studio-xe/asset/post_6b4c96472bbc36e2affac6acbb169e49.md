
```
LISTING 15-7 (continued)

217: // Call extrapolation function within the filter
218: extrapolateLightArBB( T, c_vTracksArBB.MC_x, T[4], magFieldArBB );
219:
220: // Reload vT with new contents of T
221: vtT.set<0>( T[0] );
222: vtT.set<1>( T[1] );
223: vtT.set<2>( T[2] );
224: vtT.set<3>( T[3] );
225: vtT.set<4>( T[4] );
226: vtT.set<5>( T[5] );
227:
228: // Reload vTC with new contents of C
229: vtC.set<0>( C[0] );
230: vtC.set<1>( C[1] );
231: vtC.set<2>( C[2] );
232: vtC.set<3>( C[3] );
233: vtC.set<4>( C[4] );
234: vtC.set<5>( C[5] );
235: vtC.set<6>( C[6] );
236: vtC.set<7>( C[7] );
237: vtC.set<8>( C[8] );
238: vtC.set<9>( C[9] );
239: vtC.set<10>( C[10] );
240: vtC.set<11>( C[11] );
241: vtC.set<12>( C[12] );
242: vtC.set<13>( C[13] );
243: vtC.set<14>( C[14] );
244: }
```

## SUMMARY

This case study was used as an introduction to ArBB. Starting with a serial version of the track-fitting application, the program was altered in many steps before finally producing a parallel version.

ArBB is an excellent parallelism tool for programs that are heavily data-centric. Its containers, pseudo data objects that can be bound to existing C/C++ data, allow calculations through the use of simple mathematical operators between them. The ArBB libraries overlay complex operations between arrays and matrices (even of different sizes) as if they were single variables.

As a programmer, you are not explicitly responsible for any parallelization in ArBB. This means data races and other such problems that can occur due to parallelization are eliminated. ArBB’s methods also ensure a balanced load between the threads of a parallel program.

Because of the JIT compiler, ArBB “future-proofs” your application against new CPU architectures. When an ArBB function is first called, the JIT compiler generates code tuned to its runtime environment.

Chapter 16, “Parallelizing Legacy Code,” looks at some of the issues you might face when parallelizing old code. Using the Dhrystone benchmark, the code is made parallel using OpenMP and Cilk Plus.

![](img/95510668a15e5b51abb9eb70491c7c24_496_0.png)

## Parallelizing Legacy Code

### WHAT'S IN THIS CHAPTER?

- Introducing the Dhrystone benchmark
- Parallelizing the C version
- Parallelizing the C++ version

One of the biggest challenges programmers face is making existing code parallel. The older and bigger the code, the more difficult the task is. Successful parallelism should lead to improved performance and scalability without having to make wholesale changes to the code.

Legacy code represents the huge investment of time and effort that programmers have made. For most programmers, maintaining and modifying legacy code is a significant headache, because it often includes the following characteristics:

- Large, monolithic code base
- Unknown or misunderstood content
- Old-style programming
- Ubiquitous use of global variables

This case study begins by introducing the Dhrystone benchmark, and then explores adding parallelism to the code using OpenMP and Cilk Plus. The hands-on activities give you an opportunity to try out the different approaches. You explore the following ways of adding parallelism to the benchmark:

- Synchronizing shared variable access
- Duplicating global variables
- Wrapping the application in a C++ class
- Using Cilk Plus holders

Taking the original serial version of the Dhrystone benchmark, the first three attempts at parallelization use OpenMP, and the last attempt uses Cilk Plus. In all these attempts, the following questions are addressed:

- Will adding parallelism improve the performance of the code?
- Can the parallelism be added without too much programming effort?

### INTRODUCING THE DHRYSTONE BENCHMARK

The Dhrystone benchmark is a typical example of code written in the 1980s, with versions available in C, Pascal, and Ada. Its intention was to reflect good programming practices of the day, and was designed to be an easy-to-use integer benchmark that could be used to compare the performance of different CPUs and compilers.

When I first attempted to make the benchmark parallel, I spent a lot of time studying the code to understand what it was doing. Thankfully, the intentions of the author are well documented in several white papers. The benchmark itself also includes five pages of notes in the source code. In this respect, the benchmark is not typical of code that you might have to work on.

The benchmark uses old-style K&R programming, with its obsolete calling convention, lack of function prototypes, and missing return types in the function definitions. K&R C is so called after the 1978 edition of *The C Programming Language*, by Brian Kernighan and Dennis Ritchie. Even though the language has been superseded by ANSI C, many compilers, including the Intel compiler, can still support K&R C code. Part of this case study involves using C++ files rather than C files, which meant much of the quirkiness of K&R-style coding had to be attended to before the code could be compiled successfully.

### The Structure of the Code

The Dhrystone benchmark code is not huge; it is split among 12 functions over two files (see Figure 16-1). The main file, `dhryst_1.c`, consists of a number of global variables, the `main()` function, and a collection of test routines. The second file, `dhryst_2.c`, has a number of test functions that are called from within the test loop of `main()`. Each iteration of the loop is classed as one Dhrystone. Any code executed outside of the loop does not contribute to the benchmark results.

After the benchmark runs, the results are printed to the screen. The main reason for including the print routines is *not* to verify the results — that is a secondary requirement. The real reason for adding this code is to make sure that the results of the benchmark are used. If the results were not used, there would be a danger that the optimization phase of the compiler would see the benchmark as being "unused" or "dead" code and proceed to optimize it away.

### Global and Shared Variables

The benchmark has a mixture of global and local variables. Within the `main()` function there is a central `for` loop that will become the target of the parallelization effort. As shown in Figure 16-1, both global and local variables are declared outside this loop. This means that all these variables will be shared between the parallelized loop and possibly lead to data races. These shared variables will become the biggest problem to overcome.

![](img/95510668a15e5b51abb9eb70491c7c24_498_0.png)

The /Qdiag-enable:thread Intel compiler option produces threading-related diagnostic messages, including information about global variables. The compiler reports that 12 global variables are accessed more than 50 times (see Table 16-1). Access to these variables and the shared local variables will need to be protected so that only one thread can access them at any one time.

### TABLE 16-1: Global Variables Reported by /Qdiag-enable:thread

| VARIABLE | NUMBER OF TIMES ACCESSED |
| :--- | :--- |
| Arr_2_Glob | 2 |
| Begin_Time | 2 |
| Bool_Glob | 3 |
| Ch_1_Glob | 4 |
| Ch_2_Glob | 3 |
| Dhrystones_Per_Second | 2 |
| End_Time | 2 |
| Int_Glob | 5 |
| Microseconds | 2 |
| Next_Ptr_Glob | 7 |
| Ptr_Glob | 17 |
| User_Time | 4 |

### THE HANDS-ON PROJECTS

Six projects are associated with this case study (see Table 16-2). You can rebuild each of these projects yourself in Activities 16-1 to 16-6. The first three activities use C, starting with the original C code, and the last three activities use C++. Each of the following sections describes the steps that were taken to implement the different approaches. At the end of each section, a hands-on activity gave instructions on how to build the new version. All the code changes are already included in the project files; all you need to do is navigate to the correct directory and follow the build instructions.

| ACTIVITY | MODEL | APPROACH | TYPE | PROJECT NAME |
|---|---|---|---|---|
| 16-1 | Serial | The original code | C | 16-1-ORGFILES |
| 16-2 | OpenMP | Synchronizing shared variable access | C | 16-2-OMP-C |
| 16-3 | OpenMP | Duplicating global variables | C | 16-3-OMP-DUP |
| 16-4 | Serial | Converting to C++ | C++ | 16-4-CPPFILES |
| 16-5 | OpenMP | Application wrapping | C++ | 16-5-WRAPEVERYTHING |
| 16-6 | Cilk Plus | Using Cilk Plus holders | C++ | 16-6-CILKHOLDER |

### Building the Projects

Within each project folder is a Makefile. You need to edit this file, as follows, so that the correct OS-specific include file is used:

```
## TODO: EDIT next set of lines according to OS

include ../CONFIG/windows.inc
#include ../CONFIG/linux.inc
```

To build a project, simply call nmake on Windows, or make on Linux.

### Project Targets

The Makefile has a number of different targets that can be built (see Table 16-3).

After building any of the hotspot, concurrency, or datarace targets, you can examine the results by using Amplifier XE (for hotspot and concurrency) or Inspector XE (for datarace) to view the results. See the section “Viewing the Results” for more information.
