
## Acknowledgments

This book would not have been possible without the contributions of many people.

Initially, we would like to thank the anonymous and few non-anonymous reviewers who commented on our book proposal and the final draft: Eduardo Cesar Galobardes, Ahmad Al-Khasawneh, and Mohammad Olaiwat.

Moreover, we would like to thank our colleagues who thoroughly peer-reviewed the chapters and provided essential feedback: André Müller for his valuable advice on C++ programming, Robin Kobus for being a tough code reviewer, Felix Kallenborn for his steady proofreading sessions, Daniel Jünger for constantly complaining about the CUDA chapter, as well as Stefan Endler and Elmar Schömer for their suggestions.

Additionally, we would like to thank the staff of Morgan Kaufmann and Elsevier who coordinated the making of this book. In particular we would like to mention Nate McFadden.

Finally, we would like to thank our spouses and children for their ongoing support and patience during the countless hours we could not spend with them.

## INTRODUCTION

### Abstract

In the recent past, teaching and learning of parallel programming has become increasingly important due to the ubiquity of parallel processors in portable devices, workstations, and compute clusters. Stagnating single-threaded performance of modern CPUs requires future computer scientists and engineers to write highly parallelized code in order to fully utilize the compute capabilities of current hardware architectures. The design of parallel algorithms, however, can be challenging especially for inexperienced students due to common pitfalls such as race conditions when concurrently accessing shared resources, defective communication patterns causing deadlocks, or the non-trivial task of efficiently scaling an application over the whole number of available compute units. Hence, acquiring parallel programming skills is nowadays an important part of many undergraduate and graduate curricula. More importantly, education of concurrent concepts is not limited to the field of High Performance Computing (HPC). The emergence of deep learning and big data lectures requires teachers and students to adopt HPC as an integral part of their knowledge domain. An understanding of basic concepts is indispensable for acquiring a deep understanding of fundamental parallelization techniques. The goal of this chapter is to provide an overview of introductory concepts and terminologies in parallel computing. We start with learning about speedup, efficiency, cost, scalability, and the computation-to-communication ratio by analyzing a simple yet instructive example for summing up numbers using a varying number of processors. We get to know about the two most important parallel architectures: distributed memory systems and shared memory systems. Designing efficient parallel programs requires a lot of experience and we will study a number of typical considerations for this process such as problem partitioning strategies, communication patterns, synchronization, and load balancing. We end this chapter with learning about current and past supercomputers and their historical and upcoming architectural trends.

### Keywords

Parallelism, Speedup, Parallelization, Efficiency, Scalability, Reduction, Computation-to-communication ratio, Distributed memory, Shared memory, Partitioning, Communication, Synchronization, Load balancing, Task parallelism, Prefix sum, Deep learning, Top500

### CONTENTS

- 1.1 Motivational Example and Its Analysis ........................ 2
- The General Case and the Computation-to-Communication Ratio ........ 8
- 1.2 Parallelism Basics ............................................ 10
- Distributed Memory Systems ........................................ 10
- Shared Memory Systems ............................................. 11
- Considerations When Designing Parallel Programs .................... 13
- 1.3 HPC Trends and Rankings ............................................ 16
- 1.4 Additional Exercises .................................................... 18

### 1.1 MOTIVATIONAL EXAMPLE AND ITS ANALYSIS

In this section we learn about some basic concepts and terminologies. They are important for analyzing parallel algorithms or programs in order to understand their behavior. We use a simple example for summing up numbers using an increasing number of processors in order to explain and apply the following concepts:

- **Speedup.** You have designed a parallel algorithm or written a parallel code. Now you want to know how much faster it is than your sequential approach; i.e., you want to know the speedup. The speedup ($S$) is usually measured or calculated for almost every parallel code or algorithm and is simply defined as the quotient of the time taken using a single processor ($T(1)$) over the time measured using $p$ processors ($T(p)$) (see Eq. (1.1)).

  $$S = \frac{T(1)}{T(p)} \quad (1.1)$$

- **Efficiency and cost.** The best speedup you can usually expect is a *linear speedup*; i.e., the maximal speedup you can achieve with $p$ processors or cores is $p$ (although there are exceptions to this, which are referred to as *super-linear speedups*). Thus, you want to relate the speedup to the number of utilized processors or cores. The *Efficiency* $E$ measures exactly that by dividing $S$ by $P$ (see Eq. (1.2)); i.e., linear speedup would then be expressed by a value close to 100%. The cost $C$ is similar but relates the runtime $T(p)$ (instead of the speedup) to the number of utilized processors (or cores) by multiplying $T(p)$ and $p$ (see Eq. (1.3)).

  $$E = \frac{S}{p} = \frac{T(1)}{T(p) \times p} \quad (1.2)$$

  $$C = T(p) \times p \quad (1.3)$$

- **Scalability.** Often we do not only want to measure the efficiency for one particular number of processors or cores but for a varying number; e.g. $P = 1, 2, 4, 8, 16, 32, 64, 128$, etc. This is called *scalability analysis* and indicates the behavior of a parallel program when the number of processors increases. Besides varying the number of processors, the input data size is another parameter that you might want to vary when executing your code. Thus, there are two types of scalability: *strong scalability* and *weak scalability*. In the case of strong scalability we measure efficiencies for a varying number of processors and keep the input data size fixed. In contrast, weak scalability shows the behavior of our parallel code for varying both the number of processors and the input data size; i.e. when doubling the number of processors we also double the input data size.

- **Computation-to-communication ratio.** This is another important metric influencing the achievable scalability of a parallel implementation. It can be defined as the time spent calculating divided by the time spent communicating messages between processors. A higher ratio often leads to improved speedups and efficiencies.

The example we now want to look at is a simple summation; i.e., given an array A of n numbers we want to compute $\sum_{i=0}^{n-1} A[i]$. We parallelize this problem using an array of processing elements (PEs). We make the following (not necessarily realistic) assumptions:

- Computation. Each PE can add two numbers stored in its local memory in one time unit.
- Communication. A PE can send data from its local memory to the local memory of any other PE in three time units (independent of the size of the data).
- Input and output. At the beginning of the program the whole input array A is stored in PE #0. At the end the result should be gathered in PE #0.
- Synchronization. All PEs operate in lock-step manner; i.e. they can either compute, communicate, or be idle. Thus, it is not possible to overlap computation and communication on this architecture.

Speedup is relative. Therefore, we need to establish the runtime of a sequential program first. The sequential program simply uses a single processor (e.g. PE #0) and adds the n numbers using n - 1 additions in n - 1 time units; i.e. T(1, n) = n - 1. In the following we illustrate our parallel algorithm for varying p, where p denotes the number of utilized PEs. We further assume that n is a power of 2; i.e., n = 2^k for a positive integer k.

- p = 2, PE #0 sends half of its array to PE #1 (takes three time units). Both PEs then compute the sum of their respective n/2 numbers (takes time n/2 - 1). PE #1 sends its partial sum back to PE #0 (takes time 3). PE #0 adds the two partial sums (takes time 1). The overall required runtime is T(2, n) = 3 + n/2 - 1 + 3 + 1 = n/2 + 3. Fig. 1.1 illustrates the computation for n = 1024 = 2^10, which has a runtime of T(2, 1024) = 3 + 511 + 3 + 1 = 518. This is significantly faster than the sequential runtime. We can calculate the speedup for this case as T(1, 1024) / T(2, 1024) = 1023/518 = 1.975. This is very close to the optimum of 2 and corresponds to an efficiency of 98.75% calculated dividing the speedup by the number of utilized PEs; i.e. 1.975/2.

- p = 4, PE #0 sends half of the input data to PE #1 (takes time 3). Afterwards PE #0 and PE #1 each send a quarter of the input data to PE #2 and PE #3 respectively (takes time 3). All four PEs then compute the sum of their respective n/4 numbers in parallel (takes time n/4 - 1). PE #2 and PE #3 send their partial sums to PE #0 and PE #1, respectively (takes time 3). PE #0 and PE #1 add their respective partial sums (takes time 1). PE #1 then sends its partial sum to PE #0 (takes time 3). Finally, PE #0 adds the two partial sums (takes time 1). The overall required runtime is T(4, n) = 3 + 3 + n/4 - 1 + 3 + 3 + 1 + 3 + 1 = n/4 + 13. Fig. 1.2 illustrates the computation for n = 1024 = 2^10, which has a runtime of T(4, 1024) = 3 + 3 + 255 + 3 + 3 + 1 + 3 + 1 = 269. We can again calculate the speedup for this case as T(1, 1024) / T(4, 1024) = 1023/269 = 3.803 resulting in an efficiency of 95.07%. Even though this value is also close to 100%, it is slightly reduced in comparison to p = 2. The reduction is caused by the additional communication overhead required for the larger number of processors.

- p = 8, PE #0 sends half of its array to PE #1 (takes time 3). PE #0 and PE #1 then each send a quarter of the input data to PE #2 and PE #3 (takes time 3). Afterwards, PE #0, PE #1, PE #2, and PE #3 each send a 1/8 of the input data to PE #4, PE #5, PE #6, and PE #7 (takes again time 3). Fig. 1.3 illustrates the three initial data distribution steps for n = 1024 = 2^10. All eight PEs then compute the sum of their respective n/8 numbers (takes time n/8 - 1). PE #4, PE #5, PE #6, and PE #7 send their partial sums to PE #0, PE #1, PE #2, and PE #3, respectively (takes time 3).
