+   11. Display the Bottom-up page by clicking the Bottom-up button. Expand the timeline so just the parallel region is displayed. You should notice the following:
+   * The running threads finish at about the same time.
+   * The execution time of the parallel section is shorter than you saw in step 7.

# USING THE INTEL SOFTWARE AUTOTUNING TOOL

The Intel Software Autotuning Tool (ISAT) is an experimental tool that you can use to automatically tune Cilk, OpenMP, and TBB parallel code. You can download the tool from http://software.intel.com/en-us/articles/intel-software-autotuning-tool. At the time of this writing, ISAT is available only for use in a Linux environment, although it may eventually be available for Windows as well.

ISAT works by automatically searching for the optimal values of program parameters that have a significant impact on parallel performance. Parameters include scheduling policy and granularity within the OpenMP method, task granularity within the TBB method, and cache blocking factors in matrix-intensive applications.

You control which code should be tuned by inserting directives in the form of pragmas within your existing code.

ISAT produces two outputs:

+   * Source code with the best scheduling parameters automatically added
+   * A graph of all the results (see Figure 9-18)

![](bbox=[0.12, 0.62, 0.75, 0.9])

FIGURE 9-18: Visualization of ISAT results