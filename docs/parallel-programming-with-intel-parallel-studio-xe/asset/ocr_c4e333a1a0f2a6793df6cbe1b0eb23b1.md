Single Thread (78 time units). This bar represents the running of the serial program, where the width of each block is the time taken to execute each of the 12 loops. In this example the first loop takes 1 time unit, the second loop takes 2 time units, and so on, with the final loop taking 12 time units — making a total time of 78 time units to run the serial program.

# Single thread (78 time units)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|

| Thread 1 | 1 | 2 | 3 | idle | idle |
| Thread 2 | 4 | 5 | 6 | idle | idle |
| Thread 3 | 7 | 8 | 9 | idle | idle |
| Thread 4 | 10 | 11 | | idle | 12 |

Multiple threads using default scheduling, iterations are shared out equally in one go. Thread 1 has iterations 1 to 3 Thread 2 has iterations 4 to 6 Thread 3 has iterations 7 to 9 Thread 4 has iterations 10 to 12 Unbalanced load (33 time units)

Showing idealized conditions. Scheduling does incur additional overheads not shown here.

| Thread 1 | 1 | 9 | 10 | idle |
| Thread 2 | 3 | 4 | 11 | 10 | 12 |
| Thread 3 | 5 | 6 | idle | idle |
| Thread 4 | 7 | 8 | idle | idle |

Multiple threads with dynamic scheduling of 2 iterations at a time to each free thread (30 time units)

| Thread 1 | 1 | 5 | 9 | idle | idle |
| Thread 2 | 2 | 6 | 10 | idle | idle |
| Thread 3 | 3 | 7 | 11 | idle | idle |
| Thread 4 | 4 | 8 | 12 | |

Multiple threads with dynamic scheduling of 1 iteration at a time to each free thread (20 time units)

# FIGURE 3-28: Example demonstrating unbalanced loading

Ideally, the parallelized time to run the same loop on a 4-core machine should be 78/4 = 19.5 time units; however, this is not the full story.

The default scheduling behavior for OpenMP is to distribute the loops equally to all the available threads — in this case, as follows:

+   - Thread 1 is allocated iterations 1 to 3.
+   - Thread 2 is allocated iterations 4 to 6.
+   - Thread 3 is allocated iterations 7 to 9.
+   - Thread 4 is allocated iterations 10 to 12.

When you run the parallel program under these default conditions, the result is shown by the second block of Figure 3-28. Thread 4 has all the high iterations, which take more time. Thread 4's running time is 10+11+12=33 time units, which is clearly shown in the diagram. Concurrently running thread 3 takes only 7+8+9=24 time units to execute its allocated work. Thread 2 takes 15 time units, and thread 1 takes only 6 time units. Since all threads must synchronize at the end of the parallelized loop before continuing, it means that threads 1 to 3 must wait for thread 4 to complete. A lot of time that could be otherwise used is wasted.

You can alter the scheduling preferences of OpenMP by using the scheduling clause. This clause enables you to set how many preferences each thread will be allocated — referred to as the chunk size. Each thread will execute its allocated iteration of the loop before coming back to the scheduler for more.