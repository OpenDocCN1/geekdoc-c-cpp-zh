In the first step you build the application with no optimization. You do this to make sure that your program works as expected. Sometimes an optimization step can break the application, so it’s prudent to start with an unoptimized application. Once you are confident that no errors exist in your program, it’s okay to go to the next step.

Figure 4-2 shows the Windows and Linux versions of the options used in this chapter. In most of the rest of this chapter the Windows version of the options is used, but they can be substituted with the Linux options.

> This chapter doesn’t cover step 7, implementing parallelism; that’s covered by Chapters 6–9.

# Using the Compiler's Reporting Features

For each optimization step, the Intel compiler can generate a report that is useful for gleaning what optimizations the compiler has carried out:

+   - Optimization report — Use the /Qopt-report option, as described in the section “Step 2: Use General Optimizations.”
+   - Auto-Vectorization report — Use the /Qvec-report option, as described in the section “Step 3: Use Processor-Specific Optimizations.”
+   - Auto-Parallelism report — Use the /Qpar-report option, as described in Chapter 6, “Where to Parallelize.”
+   - Guided Auto-Parallelism report — Use the /Qguide option, as described in the section “Step 6: Tune Auto-Vectorization.”

# Step 1: Build with Optimizations Disabled

Before doing any optimization you should ensure that the unoptimized version of your code works. On very rare occasions optimizing can change the intended behavior of your applications, so it is always best to start from a program you know builds and works correctly.

The /Od (-O0) option actively stops any optimizations from taking place. It generally is used while the application is being developed and inspected for errors. Single-stepping through code with a debugger is much easier with programs built at /Od. If you even end up having to look at the assembler code the compiler generates, it is much easier to understand the output from /Od than from some of the other options.

Table 4-2 shows the results of building the application with optimizations disabled using the /Od option as well as the default build (/O2). The program has a loop that executes six times, printing the time each iteration took. The table records the lowest value.