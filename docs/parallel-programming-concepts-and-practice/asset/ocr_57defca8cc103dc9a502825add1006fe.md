+   Considerations When Designing Parallel Programs .................... 13

+   1.3 HPC Trends and Rankings ............................................ 16

+   1.4 Additional Exercises .................................................... 18

# 1.1 MOTIVATIONAL EXAMPLE AND ITS ANALYSIS

In this section we learn about some basic concepts and terminologies. They are important for analyzing parallel algorithms or programs in order to understand their behavior. We use a simple example for summing up numbers using an increasing number of processors in order to explain and apply the following concepts:

+   • **Speedup.** You have designed a parallel algorithm or written a parallel code. Now you want to know how much faster it is than your sequential approach; i.e., you want to know the speedup. The speedup ($S$) is usually measured or calculated for almost every parallel code or algorithm and is simply defined as the quotient of the time taken using a single processor ($T(1)$) over the time measured using $p$ processors ($T(p)$) (see Eq. (1.1)).
+   
+   $$S = \frac{T(1)}{T(p)} \quad (1.1)$$

+   • **Efficiency and cost.** The best speedup you can usually expect is a *linear speedup*; i.e., the maximal speedup you can achieve with $p$ processors or cores is $p$ (although there are exceptions to this, which are referred to as *super-linear speedups*). Thus, you want to relate the speedup to the number of utilized processors or cores. The *Efficiency* $E$ measures exactly that by dividing $S$ by $P$ (see Eq. (1.2)); i.e., linear speedup would then be expressed by a value close to 100%. The cost $C$ is similar but relates the runtime $T(p)$ (instead of the speedup) to the number of utilized processors (or cores) by multiplying $T(p)$ and $p$ (see Eq. (1.3)).
+   
+   $$E = \frac{S}{p} = \frac{T(1)}{T(p) \times p} \quad (1.2)$$
+   
+   $$C = T(p) \times p \quad (1.3)$$

+   • **Scalability.** Often we do not only want to measure the efficiency for one particular number of processors or cores but for a varying number; e.g. $P = 1, 2, 4, 8, 16, 32, 64, 128$, etc. This is called *scalability analysis* and indicates the behavior of a parallel program when the number of processors increases. Besides varying the number of processors, the input data size is another parameter that you might want to vary when executing your code. Thus, there are two types of scalability: *strong scalability* and *weak scalability*. In the case of strong scalability we measure efficiencies for a varying number of processors and keep the input data size fixed. In contrast, weak scalability shows the behavior of our parallel code for varying both the number of processors and the input data size; i.e. when doubling the number of processors we also double the input data size.

+   • **Computation-to-communication ratio.** This is another important metric influencing the achievable scalability of a parallel implementation. It can be defined as the time spent calculating divided by the time spent communicating messages between processors. A higher ratio often leads to improved speedups and efficiencies.