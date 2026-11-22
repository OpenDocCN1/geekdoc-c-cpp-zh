# TABLE 4-2: Results of Running the /Od and /O2 Builds

| BUILD MACHINE | /Od | /O2 |
|---|---|---|
| Core 2 laptop | 3.041 | 0.474 |
| Sandy Bridge | 2.164 | 0.293 |
| Sandy Bridge (with Turbo Boost) | 1.588 | 0.211 |
| Xeon workstation | 1.325 | 0.238 |

If you are benchmarking on a machine that supports Turbo Boost Technology, it is better that you disable it in the computer's BIOS before proceeding. When Turbo Boost Technology is turned on, the clock speed of the CPU can dynamically change, depending on how busy the CPU is, which can distort the results. Of course, you should turn it back on again at the end.

Another technology that can lead to an inconsistent set of benchmarks is Intel Hyper-Threading Technology. When hyper-threading is enabled, the processor looks as though it has twice as many cores as it really has. This is done by sharing the execution units and using extra electronics that save the state of the various CPU registers. One side effect of using hyper-threading is that the results of your benchmarks can be distorted as the different hyper-threads contend for resources from the execution units.

Many optimization practitioners choose to turn off both Turbo Boost Technology and Hyper-Threading Technology so that they get more consistent results in the different stages of tuning. You should be able to disable both technologies in the BIOS of your PC. See your PC's handbook for instructions.

The Intel compiler assumes that you are building code for a computer that can support SSE2 instructions. If you are building for a very old PC (for example, a Pentium 3), you will need to add the option /arch:IA32 (Windows) or -mia32 (Linux) for your code to run successfully. Architecture-specific options are discussed more in the section “Step 3: Use Processor-Specific Optimizations.”

You can try out this first step for yourself in Activity 4-1.

# ACTIVITY 4-1: BUILDING AN UNOPTIMIZED VERSION OF THE EXAMPLE APPLICATION

In this activity you build an unoptimized version of the example application.

# Setting Up the Build Environment

+   1. Copy the contents of Listing 4-5 into the separate source files.
+   2. Copy the makefile from Listing 4-6. If you are using Linux, you will need to comment out the Windows-specific variables at the beginning of the makefile and uncomment the Linux variables.