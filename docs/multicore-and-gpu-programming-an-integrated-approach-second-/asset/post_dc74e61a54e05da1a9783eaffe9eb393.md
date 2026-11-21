
![](img/3bb2d26f75394d1c5a3c31f11b290faf_42_0.png)

![](img/3bb2d26f75394d1c5a3c31f11b290faf_42_1.png)

## 1.4 Performance metrics

The motivation driving the multicore hardware and software efforts is the extraction of more performance: shorter execution time, bigger problems and datasets, etc. It is clear that an objective criterion or criteria are needed to be able to assess how effective or beneficial such efforts are.

At the very least, a parallel program should be able to beat in terms of execution time its sequential counterpart (but this is not something you can take to the bank every time). The improvement in execution time is typically expressed as the **speedup**, which is formally defined as the following ratio:

```
speedup = \frac{t_{seq}}{t_{par}}
```

where $t_{seq}$ is the execution time of the sequential program and $t_{par}$ is the execution time of the parallel program for solving the same instance of a problem.

Both $t_{seq}$ and $t_{par}$ are wall-clock times, and as such they are not objective. They can be influenced by:

- the skill of the programmer who wrote the implementations,
- the choice of compiler (e.g., GNU C++ versus Intel C++),
- the compiler switches (e.g., turning optimization on/off),
- the operating system,
- the type of filesystem holding the input data (e.g., EXT4, NTFS, etc.),
- the time of day (different workloads, network traffic, etc.).

In order to have some level of confidence on reported speedup figures, one should abide by the following rules:

- 1. All programs (sequential and parallel) should be tested on identical software and hardware platforms and under similar conditions.
- 2. The sequential program should be the fastest known solution to the problem at hand.

The second one is the least obvious of the two, but it is a crucial requirement: parallel algorithms are completely different beasts than their sequential counterparts. In fact, a sequential algorithm may not have a parallel derivative. It is even possible that a parallel derivative is infeasible to create.

The reason behind the second requirement is a fundamental one: the elevated – and expensive in terms of development cost – effort required to implement a parallel program is justified only if it yields tangible benefits.

The speedup offered by a parallel algorithm for a given number of processors can still vary based on the input data (an example illustrates this point later in this section). For this reason, it is customary to report average figures for the speedup after testing the two programs on a wide collection of inputs of the same size, or even the average, maximum, and minimum observed.

Speedup tells only part of the story: it can tell us if it is feasible to accelerate the solution of a problem, e.g., if speedup > 1. It cannot tell us if this can be done efficiently, i.e., with a modest amount of resources. The second metric employed for this purpose is efficiency. Efficiency is formally defined as the following ratio:

```
efficiency = \frac{speedup}{N} = \frac{t_{seq}}{N \cdot t_{par}}, \quad (1.2)
```

where $N$ is the number of CPUs/cores employed for the execution of the parallel program. One can interpret the efficiency as the average percentage of time that a node is utilized during the parallel execution. If efficiency is equal to 100%, this means that the speedup is $N$, and the workload is equally divided between the $N$ processors, which are utilized 100% of the time (they are never idle during execution). When speedup = $N$, the corresponding parallel program exhibits what is called linear speedup.

This, unfortunately, is an ideal scenario. When multiple processors work towards the accomplishment of a goal, they spend time coordinating with each other, either

![](img/3bb2d26f75394d1c5a3c31f11b290faf_44_0.png)

by exchanging messages or by handling shared resources. The activity related to coordination robs CPU time that ultimately reduces speedup below N.

Fig. 1.12 shows speedup and efficiency curves for a sample program that calculates the definite integral of a function by applying the trapezoidal rule algorithm. The computational load is controlled by the number of trapezoids used for the calculation. The results plotted in Fig. 1.12 were obtained on an i7 950 quad-core CPU and averaged over 10 runs.

There is a discrepancy here for the cautious reader: if we only have a quad-core CPU, how can we test and report speedup for eight threads?

The i7 950 quad-core CPU supports a technique called hyperthreading, which allows a CPU core to run two software threads by duplicating parts of the CPU hardware. A CPU that has this feature enabled appears as having twice the number of physical cores it actually has. Unfortunately, the performance is increased on average by only 30%, which is very different from the twofold increase suggested. In that regard, the results reported in Fig. 1.12 are skewed, since on the given platform we do not have eight distinct physical CPUs on which to run eight threads.

However, the deterioration observed in efficiency with an increased number of threads is not bogus: it is typical behavior for parallel applications, although the degree of deterioration is application-specific. It all comes down to what we can generally call the coordination cost, and this can only increase when more parties/CPUs talk to each other.

In that regard, Fig. 1.12 serves two purposes: (a) it illustrates what typical speedup and efficiency curves look like and (b) it raises awareness about proper experimentation techniques. Measuring performance should involve real hardware resources and not the virtual provided by hyperthreading.

The ideal speedup curve in Fig. 1.12(a) acts as a measure of how successful our parallel program is. As we mentioned, this is the upper bound of performance. But not always!

There are situations where speedup > N and efficiency > 1, in what is known as a superlinear speedup scenario. According to the interpretation we gave to efficiency, this seems like an impossible case. However, we should keep in mind that sequential and parallel programs process their input data in different ways, following different execution paths. So, if the aim of a program is the acquisition of an item in a search space, a parallel program may reach this point far sooner than the number of computing resources utilized would suggest, just by following a different route to reach it.

This is of course not a typical case that can materialize under application- and input data-specific circumstances. As an example, let us consider the problem of acquiring the encryption key of a ciphertext. In the DES encryption standard, a secret number in the range [0, 2^56 – 1] is used as the key to convert a message (plaintext) to a scrambled unreadable mess (ciphertext). A brute force attack on a ciphertext would involve trying out all the keys until the decoded message could be identified as a readable text. If we assume that each attempt to decipher the message costs time T on a single CPU, if the key was the number 2^55, then a sequential program would take t_seq = (2^55 + 1)T time to solve the problem.

If we were to employ two CPUs to solve the same problem and we partitioned the search space of 2^56 keys equally among the two CPUs, i.e., range [0, 2^55 – 1] to the first one, then the key would be found by the second CPU after only one attempt! We would then have speedup_2p = \frac{(2^{55}+1)T}{T} = 2^{55} + 1 and efficiency 2p = \frac{2^{55}+1}{2} \approx 2^{54}.

It would seem quite natural to expect that throwing more computing resources to a problem, i.e., increasing N, would reduce the execution time. This is a fallacy! And our simple example could prove it: what happens if three CPUs are utilized? The first CPU would be assigned the range [0, \frac{1}{3}2^{56} – 1], the second one the range [\frac{1}{3}2^{56}, \frac{2}{3}2^{56} – 1], and the third the range [\frac{2}{3}2^{56}, 2^{56} – 1]. So the second processor will find the solution after 2^55 – [\frac{2^{56}}{3}] tries, resulting in a speedup of speedup_3p = \frac{(2^{55}+1)T}{\frac{2^{55}}{3}T} = \frac{3(2^{55}+1)}{2^{55}} \approx 3 substantially inferior to speedup 2p.

Speedup covers the efficacy of a parallel solution: is it beneficial or not? Efficiency is a measure of resource utilization: how much of the potential afforded by the computing resources we commit is actually used? A low efficiency indicates a poor design, or at least one that should be further improved.
