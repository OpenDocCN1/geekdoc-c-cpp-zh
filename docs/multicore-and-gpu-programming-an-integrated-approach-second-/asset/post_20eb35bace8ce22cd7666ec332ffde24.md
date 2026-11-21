
Finally, we would like to know how a parallel algorithm behaves with increased computational resources and/or problem sizes: does it scale?

In general, **scalability** is the ability of a (software or hardware) system to handle a growing amount of work efficiently. In the context of a parallel algorithm and/or platform, scalability translates to being able to (a) solve bigger problems and/or (b) incorporate more computing resources.

There are two metrics used to quantify scalability: strong scaling efficiency (related to (b)) and weak scaling efficiency (related to (a)).

**Strong scaling efficiency** is defined by the same equation as the generic efficiency defined in equation (1.2):

```
strong scaling efficiency (N) = \frac{t_{seq}}{N \cdot t_{par}}. (1.3)
```

It is a function of the number N of processors employed to solve the same problem as a single processor.

**Weak scaling efficiency** is again a function of the number N of processors employed, defined by

```
weak scaling efficiency (N) = \frac{t_{seq}}{t'_{par}}. (1.4)
```

where t'_{par} is the time to solve a problem that is N times bigger than the one the single machine is solving in time t_{seq}.

There are a number of issues with calculating scaling efficiency when GPU computing resources are involved: what is the value of N that should be used? GPUs typically have hundreds or thousands of cores but it would be awkward or just bad science to report as t_{seq} the time of executing on a single GPU core. If we choose to report as t_{seq} the time of execution of a single CPU core, are we justified to use the total number of GPU cores as N when calculating efficiency? Also, a GPU is a hosted device, i.e., it needs a CPU to perform I/O on its behalf. Does that CPU count? It is clear that efficiency can be calculated in many different ways under such circumstances. To avoid the controversy, we report only speedup figures in the case studies covered that involve heterogeneous platforms.

## 1.5 Predicting and measuring parallel program performance

Building a parallel application is substantially more challenging than its sequential equivalent. A programmer has to tackle coordination problems, such as proper access to shared resources, load balancing issues, i.e., dividing the workload among the available computing resources so as to minimize execution time, termination problems, i.e., halting the program in a coordinated fashion, and others.

Embarking on such an endeavor should be attempted only when the application can actually benefit from it by providing an accelerated problem solution. Development costs dictate that one cannot just implement multiple alternative designs and test them in order to select the best one, or worse, evaluate the feasibility of the project. This might be possible for the simplest of problems, but even then it would be preferable if we could determine a priori the best development route to follow.

The development of a parallel solution to a problem starts with the development of its sequential variant! This seems like an oxymoron, but just try to answer these questions: how can we know how much faster a parallel solution to a problem is if we do not have a sequential solution to compare against? We need a baseline and this can only be obtained from a sequential solution. Also, how can we check if the solution produced by the parallel program is correct? Not that the output of a sequential program is guaranteed to be correct, but it is much easier to get it to be correct.

The development of the sequential algorithm and associated program can also provide essential insights into the design that should be pursued for parallelization. The issue is a practical one, as we need to answer the following questions related to the feasibility and cost effectiveness of the parallel program:

- Which are the most time-consuming parts of the program? These should be the prime candidates for parallel execution.
- Once these parts are identified and assuming that they can be parallelized, how much performance gain can be expected?

A clarification is needed here: the sequential program that is required is not just any sequential program that solves the same problem. It has to be the sequential implementation of the same algorithm that is being parallelized.7 For example, if we need to sort data in parallel, an algorithm that is suited for a parallel implementation is bucket sort. A sequential implementation of bucket sort can help us predict the parallel performance and also pinpoint the most time-consuming parts of the algorithm. A sequential implementation of quicksort can provide baseline performance information but it cannot contribute to any of the two questions posed above.

Once the sequential version is implemented, we can use a profiler to answer these questions. A profiler is a tool that collects information about how frequently parts of a program are called, how long their duration is, and how much memory is used. Profilers use a number of different techniques to perform their task. The most commonly used techniques are:

- **Instrumentation:** modifies the code of the program that is being profiled, so that information can be collected, e.g., incrementing a special counter before every instruction to be executed. This results in very accurate information, but at the same time increases the execution time substantially. This technique requires re-compilation of the target program.
- **Sampling:** the execution of the target program is interrupted periodically, in order to query which function is being executed. Obviously, this is not as accurate as

![](img/3bb2d26f75394d1c5a3c31f11b290faf_48_0.png)

### FIGURE 1.13

A sample screenshot of kcachegrind, showing the results of the profiling of a sequential bucket sort implementation that switches to quicksort for smaller buckets.

instrumentation, but the program does not require recompilation and the execution time is only slightly disturbed.

The valgrind analysis tool collection contains an instrumentation-based profiler. The instrumentation is performed right before the profiling takes place, which means there is no need for user intervention. This is an example of how it can be called:

```
$ valgrind --tool=callgrind ./bucketsort 10000000
```

where ./bucketsort 10000000 are the program to be profiled and its arguments.

The outcome is a file called “callgrind.out,” which holds the results of the analysis. This can be visualized by a front-end program like kcachegrind. A sample screenshot is shown in Fig. 1.13.

Experience and intimate knowledge of the problem domain are assets that can allow someone to pinpoint the “hotspots” that need to be parallelized without profiling a sequential program.

However, the profiler can help us answer the second question posed above, about the potential performance we can extract from a parallel solution. Traditionally, this is done by approximate mathematical models that allow us to capture the essence of the computation that is to be carried out. The parameters of these models can be estimated via profiling the sequential application. In the following section, we describe Amdahl’s law, which is based on such a simple model.

Regardless of the mathematical model performance predictions, real-life testing of the implemented parallel design must be conducted for two reasons: correctness and performance. The correctness of the parallel implementation must be verified. Parallel programs can behave in a non-deterministic manner, as events occurring in an unspecified order relative to each other may influence the outcome of the computation. Non-determinism – unless planned for – is an undesirable characteristic that must be rooted out if it exists. Also, testing can reveal weaknesses with the original design or performance problems that need to be addressed.

The following list contains guidelines for conducting a proper experimental procedure:

- The duration of the whole execution should be measured, unless specifically stated otherwise. For example, if only a part of a program is to be parallelized, speedup and efficiency could be calculated only for that particular part of the execution timeline. However, overall times could serve to put into perspective the impact of the parallel solution and whether it is cost-effective or not. For example, a program that needs 100 seconds for solving a problem would still require 90.1 seconds if a 10% part of it was executed with a speedup of 100x.
- Results should be reported in the form of averages over multiple runs, possibly including standard deviations. The number of runs is application-specific, as for example repeating an experiment that lasts for 3 days 100 times and for many different scenarios would be totally unrealistic. However, to counter this, averaging over three runs can only produce unreliable statistical figures. So, a careful balance must be struck.
- Outliers, i.e., too big or too small results, should be excluded from the calculation of the averages as they typically are expressions of an anomaly (e.g., running out of main memory or changes in the workload of the machines). However, care should be given so that unfavorable results are not brushed away instead of being explained.
- Scalability is paramount, so results should be reported for a variety of input sizes (ideally covering the size and/or quality of real-life data) and a variety of parallel platform sizes.
- Test inputs should vary from very small to very big, but they should always include problem sizes that would be typical of a production environment, if these can be identified.
- When multicore machines are employed, the number of threads and/or processes should not exceed the number of available hardware cores, if efficiency is to be calculated. Hyperthreading is a special case, as this technology makes a CPU appear to the operating system as having twice (or more) the number of cores it actually has. However, these logical cores do not match the capabilities of full-blown cores. So, although the operating system may report the availability of, e.g., eight cores, the corresponding hardware resources are just not there, in effect compromising any scalability analysis. Ideally, hyperthreading should be disabled for measuring scalability or the number of threads should be limited to the number of hardware cores. There are cases where having more threads than cores is beneficial: if some of them block for whatever reason, the remaining can still utilize the CPUs. However,
