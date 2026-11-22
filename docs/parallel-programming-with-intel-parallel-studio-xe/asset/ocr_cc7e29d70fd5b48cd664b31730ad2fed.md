+   > The program has more Wait Time than CPU Time. Wait Time is the amount of time the threads are waiting for a resource. CPU Time is the sum of the time each core has spent executing code.

You can use the Amplifier XE command-line interface to generate a hotspot report. The example shown in Figure 9-2 generates a hotspot report, with the results grouped by openmp-task. This is a convenient way of seeing how much time the parallel for loop (in lines 51–60 of ParallelPrime .cpp) took.

```
amplxe-cl -report hotspots -group-by openmp-task
Using result path 'C:\\e\\Perf\\00cc'
Executing actions 75 % Generating a report
OpenMP Regions CPU Time Idle:CPU Time Poor:CPU Time Ok:CPU Time Ideal:CPU Time Over:CPU Time
--------------------------------------------------------------
GetPrimes:51-60 54.901 15.739 39.162 0 0 0
[Outside] 0.150 0 0.150 0 0 0
Executing actions 100 % done
```

FIGURE 9-2: A command line hotspot report

Notice that no results folder is passed to Amplifier XE, which causes Amplifier XE to use the most recently generated results.

From the results, you can see the following:

+   > The parallel region consumes most of the execution time of the program. This is good; it means that any improvement you make in the parallel section of the code will positively impact the performance of the whole program.

+   > The concurrency rate of the parallel region is Poor. A well-tuned parallel program should have a concurrency of at least OK.

+   > For 20 percent of the time, the parallel region is Idle. A well-tuned parallel program ideally should have no Idle time.

# ACTIVITY 9-1: DEFINING A BASELINE

In this activity you build the code from Listings 9-4 and 9-5 and use Amplifier XE to look at how parallel the resulting program is. You can run this activity on Linux or Windows.

# Building and Running the Program

+   1. Copy the source code in Listing 9-4 into a file named ParallelPrime .cpp, and the source code in Listing 9-5 into a file named wtime .c.

+   2. Build the program with the following command:

# WINDOWS

```
icl /O2 /Zi /Qopenmp /Ql ParallelPrime.cpp wtime.c -o 9-1.exe
```