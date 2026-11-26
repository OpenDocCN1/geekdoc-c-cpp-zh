By default, the autovectorizer is on and will attempt to vectorize all loops that it determines will benefit. The `loop_no_vector` pragma disables the autovectorizer for the loop that follows the pragma.

# Task Parallelism

Task parallelism, shown in Figure 7.4, decomposes a problem into distinct tasks that may share data. The tasks are executed at the same time, performing different functions. Because the number of tasks is fixed, this type of parallelism has limited scalability. It is supported by major operating systems and many programming languages and is generally used to improve the responsiveness of programs. For example, the average, minimum value, binary, or geometric mean of a dataset may be computed simultaneously by assigning each computation to a separate task [Plakosh 2009].

![](bbox=[0.23, 0.17, 0.77, 0.41])

Figure 7.4. Task parallelism (Source: [Reinders 2007])

# 7.3. Performance Goals

In addition to the notion of parallel computing, the term *parallelism* is used to represent the ratio of work (the total time spent in all the instructions) to span (the time it takes to execute the longest parallel execution path, or the critical path). The resulting value is the average amount of work performed along each step of the critical path and is the maximum possible speedup that can be obtained by any number of processors. Consequently, achievable parallelism is limited by the program structure, dependent on its critical path and amount of work. Figure 7.5 shows an existing program that has 20 seconds of work and a 10-second span. The work-to-span ratio provides little performance gain beyond two processors.

![](bbox=[0.25, 0.595, 0.75, 0.93])

Figure 7.5. Achievable parallelism is limited by the structure (Source: Adapted from [Leiserson 2008]).