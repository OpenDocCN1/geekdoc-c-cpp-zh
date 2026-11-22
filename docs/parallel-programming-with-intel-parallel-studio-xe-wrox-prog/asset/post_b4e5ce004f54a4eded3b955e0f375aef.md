

![](img/6cf231bd95f5ddb5207149d4a602ff55_92_0.png)

FIGURE 3-5: Serial timings for 100,000 iterations using the Microsoft compiler

## Using the Intel Compiler

The first version of the program was built using the Microsoft compiler. To change to use the Intel compiler, follow these steps within the Microsoft Visual Studio environment:

- 1. Select Project → Intel C++ Composer XE → Use Intel C++.

A pop-up box asks if you want your project to be reconfigured for using the Intel C++ compiler. Click OK. It is prudent to just check that the project properties remain the same.

- 2. Build and run the program and compare the results. Remember to use Ctrl+F5 to run.

You should find that the executable runs a lot faster, as shown in Figure 3-6. This is because the Intel compiler optimizer is smarter about removing and refactoring redundant or expensive computations.

![](img/6cf231bd95f5ddb5207149d4a602ff55_92_1.png)

FIGURE 3-6: Serial timings for 100,000 iterations built with Intel compiler

The check_sum value is a constant 100000, which is the same as the number of iterations of the inner or working loop. The Total value is the result of the arithmetic calculations involved within the inner loop. If you want to reduce the time taken to run the program, make the value of VERYBIG smaller. Figure 3-7 shows the output run for a value of 10000.

![](img/6cf231bd95f5ddb5207149d4a602ff55_92_2.png)

FIGURE 3-7: Serial timings for 10,000 iterations

## Step 1: Analyze the Serial Program

The purpose of this step is to find the best place to add parallelism to the program. In simple programs you should be able to spot obvious places where parallelism might be applied. However, for any program of even just moderate complexity, it is essential that you use an analysis tool, such as Intel Parallel Amplifier XE. Although this is a rather trivial programming example, you can use the steps on more complex programs.

## Using Intel Parallel Amplifier XE for Hotspot Analysis

When Intel Parallel Studio XE was installed into Microsoft Visual Studio, it set up a number of additional toolbars, one of which is for Intel Parallel Amplifier XE (introduced in Chapter 2). Amplifier is a profiling tool that collects and analyzes data as the program runs.

This example uses Amplifier XE to look for parts of the code that are using the most CPU time; referred to as *hotspots*, they are prime candidates for parallelization.

Because Amplifier XE does slow down the execution of the program considerably, it is recommended that you run an application with reduced data. Provide data input and reduce loop iterations, where possible, to reduce the run time.

For this example, the outer loop is reduced to 1. This will not prevent Amplifier from finding the hotspots, because the outer loop merely runs through the same work loop several times. Hotspots found in the first iteration of the work loop will be the same in any further iterations of it. Also, leave `VERYBIG` set as 10000. You will need to rebuild with these new settings before using Amplifier.

> Amplifier XE is described in more detail in Chapter 6, “Where to Parallelize.”

## Starting the Analysis

To start the analysis, follow these steps:

- 1. Select New Analysis from the Amplifier XE part of the toolbar, as shown in Figure 3-8. This brings up the start-up page.

![](img/6cf231bd95f5ddb5207149d4a602ff55_93_0.png)

FIGURE 3-8: Selecting a new Amplifier analysis

- 2. Select the analysis type Hotspots, as shown in Figure 3-9. Hotspot analysis looks for code that is consuming the most CPU activity.

![](img/6cf231bd95f5ddb5207149d4a602ff55_94_0.png)

FIGURE 3-9: Start-up page of the Amplifier XE

- 3. Click the Start button. Amplifier runs a hotspot analysis on your program. Because there is no pause at the end of your program, Amplifier will both start and finish your program itself.

Figure 3-10 shows the results.

![](img/6cf231bd95f5ddb5207149d4a602ff55_94_1.png)

FIGURE 3-10: Hotspot analysis using Amplifier XE

## Drilling Down into the Source Code

Figure 3-10 shows how much CPU time was spent in each function. In this example, because there is only a single function, main, only this one entry is present. To examine the source code of the hotspot, double-click the entry for function main. This reveals the program code, with the hotspots shown as bars to their right with lengths proportional to CPU time spent on each line (Figure 3-11). Note that the code pane has been expanded within the Amplifier window, and that line numbers within Parallel Studio have been turned on.

In the code shown, Amplifier automatically centers on the line of code that consumes the most CPU time — in this case, line 43. Two groups of three lines are using most of the CPU time; these involve the loops calculating the two arithmetic series. The remaining code lines consume little CPU time in comparison and so show nothing. These arithmetic loops are the hotspots within your program. Your own computer system may give different times, but it should follow a similar pattern.

You should also note that the Amplifier results for this run are placed in the Amplifier XE folder under the project location. You can see this to the left of the screen.

![](img/6cf231bd95f5ddb5207149d4a602ff55_95_0.png)

FIGURE 3-11: Hotspot analysis using Amplifier XE, showing hotspots

Parallelization aims to place hotspots within a parallel region. You could just attempt a parallelism of each of the arithmetic loops. However, parallelization works best if the largest amount of code can be within a parallel region. Parallelizing the work loop places both sets of hotspots within the same loop.

## Step 2: Implement Parallelism using Cilk Plus

After identifying the hotspots in the code, your next step is to parallelize the code in such a way as to include the hotspots within a parallel region.

To make the code parallel, follow these steps:

- 1. Add the following include to the top of the program:

```cpp
#include <cilk/cilk.h>
```

- 2. Add a cilk_for loop by changing the C++ for loop to a cilk_for loop. Notice that you must declare the loop counter within the loop control bracket:

```cpp
// Work Loop, do some work by looping VERYBIG times
cilk_for (int j=0; j<VERYBIG; j++)
```

- 3. Change the output start message, for completeness:

```cpp
/* Output a start message
printf("Cilk Plus Parallel Timings for %d iterations \\n\\n",VERYBIG );
```

And that's it! Simple, isn't it?

Well, not quite. You have a few problems to overcome. You should rebuild a Release version of your program with VERYBIG set to 10000, but change your outer loop count back to the original 6.

When your program now runs, it creates a pool of threads, where the number of threads is usually the same as the number of cores. These threads are made ready to be available within the parallel regions. When a parallel region is reached, such as the cilk_for loop, the threads distribute the work of executing the loop among themselves dynamically. This should, in theory, speed up the execution time.

In fact, when you now run your program, you will find that instead of reducing the execution time, it has actually increased it enormously. Figure 3-12 shows the new timings, using a 4-core installation. Compare these timings with the serial version shown in Figure 3-7; the parallelized version is much slower. And remember that all 4 cores were running, so it is actually four times slower than the numbers suggest. Also, notice the values of Total and Check Sum are incorrect.

![](img/6cf231bd95f5ddb5207149d4a602ff55_96_0.png)

FIGURE 3-12: Timings for the initial Cilk Plus parallelized program

Obviously, something is wrong. The problem is, by introducing parallelism, you also introduced problems caused by concurrent execution. In the next few steps you investigate how to fix these problems by enhancing both the speed and performance of the application.

## Step 3: Debug and Check for Errors

With the introduction of parallelism into the program, the program no longer runs correctly. This step checks the program to see if any parallel-type errors exist, such as deadlocks and data races,

