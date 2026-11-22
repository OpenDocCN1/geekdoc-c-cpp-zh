
![](img/060e94bd0995d0022741c9074160fafb_41_0.png)

**FIGURE 2.11** Illustration of Gustafson's law for establishing an upper bound for the scaled speedup.

- **Example 2:** Assume that you want to write a program that should achieve a speedup of 100 on 128 processors.

(i) What is the maximum sequential fraction of the program when this speedup should be achieved under the assumption of strong scalability?
We start with Amdahl's law and then isolate _f_ as follows:

```
100 = \frac{1}{f + \frac{(1-f)}{128}} = \frac{128}{128 \cdot f + 1 - f} = \frac{128}{127 \cdot f + 1} \implies f = \frac{0.28}{127} = 0.0022 .
```

Thus, only less than 1% of your program can be serial in the strong scaling scenario!

(ii) What is the maximum sequential fraction of the program when this speedup should be achieved under the assumption of weak scalability whereby the ratio \(\gamma\) scales linearly?
We now start with Gustafson's law and then isolate _f_ as follows:

```
100 = 128 + f \cdot (1 - 128) = 128 - 127 \cdot f \implies f = \frac{28}{127} = 0.22 .
```

Thus, in this weak scaling scenario a significantly higher fraction can be serial!

Finally, we analyze how the upper bound of the scaled speedup \(S_p(\gamma)\) behaves with respect to _p_ and \(\gamma\) for different values of _f_. Since \(\gamma = 1\) refers to Amdahl's law and \(\gamma = p\) to Gustafson's law, we choose a suitable parameterization \(\gamma(p, \delta) = p^\delta\) to model the dependency of \(\gamma\) on the degree of _p_. The choice \(\delta = 0\) now refers to \(\gamma = 1\) and \(\delta = 1\) to \(\gamma = p\). The resulting expressions for the scaled speedup

![](img/060e94bd0995d0022741c9074160fafb_42_0.png)

![](img/060e94bd0995d0022741c9074160fafb_42_1.png)

**FIGURE 2.12** Functional dependency of the scaled speedup $S_\gamma(p)$ parameterized with $\gamma = p^\delta$. The parameter $\delta$ is sampled from the interval $[0, 1]$ referring to Amdahl's law for $\delta = 0$ and Gustafson's law for $\delta = 1$. The serial fraction is fixed at $f = 0.1$ (upper panel) and $f = 0.5$ (lower panel). Obviously, a smaller value of $f$ implies better scalability.

and efficiency read as follows:

```
$$S_{\gamma=p^\delta}(p) = \frac{f + (1-f) \cdot p^\delta}{f + (1-f) \cdot p^{\delta-1}} \, , \quad E_{\gamma=p^\delta}(p) = \frac{f + (1-f) \cdot p^\delta}{p \cdot f + (1-f) \cdot p^\delta} \, .$$ (2.9)
```

As we can see, the scaled speedup is bound by either 1 or 1/f for degrees $\delta \le 0$ since

```
$$\lim_{p \to \infty} \left. \frac{f + (1-f) \cdot p^\delta}{f + (1-f) \cdot p^{\delta-1}} \right|_{\delta=0} = \frac{f}{f} \quad \text{and} \quad \lim_{p \to \infty} \left. \frac{f + (1-f) \cdot p^\delta}{p \cdot f + (1-f) \cdot p^{\delta-1}} \right|_{\delta=0} = \frac{1}{f} \, .$$ (2.10)
```

In contrast, $S_{\gamma=p^\delta}(p)$ is unbounded for any $\delta > 0$, i.e. we can produce virtually any speedup if we increase the number of processing units as long as the input scaling function $\gamma(p)$ has a monotonous dependency on $p$. Fig. 2.12 illustrates the described behavior for the different serial fractions $f = 0.1$ and $f = 0.5$. Moreover, the **parallel efficiency** $E_{\gamma=p^\delta}(p)$ tends to $(1-f)$ in the limit $p \to \infty$ for the Gustafson case ($\delta = 1$) and vanishes completely for Amdahl's law ($\delta = 0$) as illustrated in Fig. 2.13. In general, one might be interested in the dependency of the amount of used processing units $p$ on the remaining parameters of the efficiency function such as $\gamma$ or $\delta$ in our case. In detail, it is of high interest how to choose suitable scaling schemes for a given algorithm with known time complexity in order to preserve high parallel efficiency while increasing the value of $p$. Linear parameterizations of the arguments ($p$ and $\delta$ in our case) that guarantee constant efficiency are called **iso-efficiency lines**. Mathematically speaking, we are interested in all tuples $(p, \delta)$ that result in the same efficiency. Unfortunately, it is not straightforward to compute analytic solutions in the general case. Numeric solutions can be obtained by locally applying the implicit function theorem. Fig. 2.13 shows the corresponding

![](img/060e94bd0995d0022741c9074160fafb_43_0.png)

**FIGURE 2.13** Functional dependency of the scaled efficiency $E_{\gamma=p^\delta}(p) = S_\gamma(p)/p$ parameterized with $\gamma = p^\delta$. The parameter $\delta$ is sampled from the interval [0, 1] referring to Amdahl's law for $\delta = 0$ and Gustafson's law for $\delta = 1$. The six curves in the $p-\delta$ plane are projected iso-efficiency lines of $E_{\gamma=p^\delta}(p)$. Obviously, we have to significantly increase the degree $\delta$ of the functional dependency of the scaling ratio $\gamma = p^\delta$ in order to preserve efficiency when increasing the number of processing units $p$.

iso-efficiency lines in the $p-\delta$ plane of the plot for our generalized scaling law. Obviously, we always have to increase the parameter $\delta$ in order to preserve parallelization efficiency for increasing values of $p$. Loosely speaking, the parallelizable part of our problem has to grow if we want to keep the same efficiency while using more processing units.

Both Amdahl's law and Gustafson's law neglect the impact of communication on the runtime of our program. An interested reader might refer to Grama et al. [3] which proposes a more general model for the analysis of iso-efficiency. We have included an exercise in Section 2.5 where you are asked to calculate the iso-efficiency function (the scaling of the problem size to keep the efficiency fixed) of a given parallel system (Jacobi iteration) considering both the computation and the communication time.

## 2.4 FOSTER'S PARALLEL ALGORITHM DESIGN METHODOLOGY

Let us assume you have been given an interesting problem or a sequential program that you are asked to parallelize. This is a challenging task since there is no single known recipe how to convert any problem or sequential program into an efficient parallel program. To make things worse there are often several different possible parallel solutions. In order to approach the parallelization problem, we have already discussed a few guidelines in Section 1.2, that we can consider when designing a parallel solution:

- Partitioning
- Communication

![](img/060e94bd0995d0022741c9074160fafb_44_0.png)

**FIGURE 2.14** Illustration of Foster's parallel algorithm design methodology. (i) A given problem is first partitioned into large number of small tasks. (ii) Communication between the tasks is then specified by linking the respective tasks. (iii) Small tasks are agglomerated into large tasks. In this case all tasks within the same column are combined thereby reducing the communication overhead to the left and right neighbor. (iv) Lastly, tasks are mapped onto processors in order to reduce the overall execution time. In this example, the six tasks are mapped onto three processors in order to achieve a good (static) load balance.

- Synchronization
- Load balancing

But how should we exactly apply these guidelines and in which order? In order to explore possible parallel solutions in a systematic fashion, Ian Foster proposed a **parallel algorithm design methodology** [2]. It consists of four stages that can be described by the acronym **PCAM** (Partitioning, Communication, Agglomeration, Mapping), as illustrated in Fig. 2.14. The first two stages aim at the discovery of (fine-grained) parallelism, while the remaining two stages focus on maximizing data locality and dividing the workload between processors.

- **Stage 1: Partitioning.** In this first stage we want to identify potential sources of parallelism by partitioning (or decomposing) the problem into small tasks. We already learned about two alternative partitioning strategies in Section 1.2: domain decomposition and functional decomposition. In a domain decomposition approach, we first determine an appropriate partitioning scheme for the data and then deal with the associated computation. In a functional decomposition approach this order is reversed: we first decompose the computation and then deal with the associated data. By applying alternative partitioning strategies to the same problem, we generally obtain different parallel solutions. Since we want to identify as much parallelism as possible in this stage, we usually aim at maximizing the number of identified tasks (called **fine-grained parallelism**). Note that data parallelism (domain decomposition) often has a finer granularity than task parallelism (functional decomposition).
