
is processed by a SM in one or more rounds denoted by \(Round_{SP}(G)\). Thus, for each block to be processed by a SM, the number of iterations denoted by \(Iteration_{Block}(G, K)\) can be calculated by Eq. (3). \(Round_{SP}\) can be calculated by Eq. (5). In the end, \(Comload_{BlockPerSM}\) is the number of rounds required for all the blocks in a grid to be processed by all the SMs in a given GPU, as calculated by Eq. (6).

```
\(T(G, K) = ExecTimePerThread(K) \times\)
\(Iteration_{Block}(G, K) \times Comload_{BlockPerSM}(G, K)\)
\(+ MemTransferTime(G, K)\) (1)

\(ExecTimePerThread(G, K) = \frac{CyclePerThread(K)}{GPU\_Clock(G)}\) (2)

\(Iteration_{Block}(G, K) = N_{wpb}(K) \times Round_{SP}(G)\) (3)

\(N_{wpb}(G, K) = \frac{N_{tpb}(K)}{N_{ipw}(G)}\) (4)

\(Round_{SP}(G) = \frac{N_{ipw}(G)}{N_{SP}(G)}\) (5)

\(Comload_{BlockPerSM}(G, K) = \frac{N_{bpq}(K)}{N_{SM}(G)}\) (6)
```

As to energy modeling, the general estimation is shown in Eq. (7). \(P(G, K)\) and \(T(G, K)\) are the estimated power consumption and the estimated execution time of kernel \(K\) on GPU \(G\), respectively. The power consumed by a kernel is related to the instructions in its assembly code. When a kernel is executed, each instruction consumes several watts. We measure the power consumed by each instruction, and use this power information to profile the power consumption for a kernel. First, a kernel is compiled by Nvidia CUDA compiler, NVCC, into object code, which is then dis-assembled into assembly code by the dis-assembler. Finally, we analyze the total power consumption of the given assembly code by power profiling.

```
\(E(G, K) = P(G, K) \times T(G, K)\) (7)
```

### 3.3 Overall Auto-tuning Framework

The auto-tuning framework in this work consists of a performance model, an energy model, and an optimization algorithm. The performance and energy model was described in Section 3.2. Here, we adopt the simulated annealing algorithm (SA) as our optimization algorithm. Algorithm 1 illustrates the detail flow of the auto-tuner based on SA. Through the \(PorE\) flag, the user specifies the target optimization criterion, that is, either performance (0) or energy consumption (1). At the beginning of auto-tuning, an initial configuration is created randomly by the function $InitSolutionCfg()$. The auto-tuner queries the PEM to get the value for the user given optimization criterion $PorE$ which is either the estimated execution time or the estimated energy consumption for the initial configuration. Let the estimated value for the initial configuration be denoted as $E(i)$. In the next step, the auto-tuner finds a new neighbor configuration $Cfg(i+1)$ using the function $FindNewCfg()$, which avoids violating user given limit on the maximum execution time ($\rho$) or the maximum energy consumption ($\lambda$). Further, the auto-tuner also queries the PEM to get the estimation information $E(i+1)$ for the neighbor configuration.

The difference between the estimated values of the two configurations $Cfg(i)$ and $Cfg(i+1)$ is denoted by the energy $\Delta E = E(i+1) - E(i)$, and is used to determine whether $E(i+1)$ is better than $E(i)$. If $\Delta E$ is less than zero, the new configuration $Cfg(i+1)$ is recorded as the best solution. If $\Delta E$ is greater than zero, it means that $Cfg(i)$ is better than $Cfg(i+1)$. There is an accepting rule that allows the auto-tuner to accept a poor configuration based on the Boltzmann distribution, that is, $Exp(\Delta E/T)$, which is compared with a random number between 0 and 1, namely $random(0, 1)$. If $Exp(\Delta E/T)$ is greater than $random(0, 1)$, then $Cfg(i+1)$ is accepted, otherwise $Cfg(i+1)$ is not accepted. If $Cfg(i+1)$ is not accepted, $Cfg(i)$ is maintained as the best solution into the next iteration. In each the temperature iteration, $T$ is multiplied by an annealing ratio $\alpha$, that decreases the temperature. Then, the auto-tuner checks whether $T$ is already less than $T_{min}$. If $T < T_{min}$, then the auto-tuner stops and declares that it has already found a near optimal configuration, otherwise, it continues to search for another neighbor configuration.

## 4 Evaluations

In this Section, we first give the experiment setup and metrics for evaluating methods. Next, several experiments are performed. The first experiment is on the fidelity of the proposed performance and energy model. In our work, fidelity is an important metric that evaluates the effectiveness of the estimation model for optimization. The second experiment evaluates SA with different annealing rates and the quality to searching time. In the last experiment, we analyze and compare the searching time of SA and the brute-force method.

### 4.1 Experiment Setup

For the experiment environment, we use a PC with an Intel Core i7-2600 CPU. There are four cores in the CPU, and the frequency is 3.4 GHz for each core. There are 16 GB memory. Further, we use 64-bit Linux Ubuntu 11.10 as our operating system. As to the target devices, our method mainly focuses on the Nvidia GPU, therefore we employ five GPU devices as shown Table 2 in our experiments. Table 3 lists the benchmarks used in our experiments, including the Rodinia [CS09] and the CUDA SDK [CUDA SDK] benchmarks.

```
+   Input:
+   - PorE : Flag for optimization target (0:Performance, 1:Energy)
+   - PEM() : Performance and energy model function
+   - Cfg(i) : Current configuration
+   - Cfg(i + 1) : Neighbor configuration
+   - \Delta E : Delta energy
+   - \alpha : Annealing rate
+   - T : Current temperature
+   - Tmin : Lower bound of temperature
+   - \rho : Maximum execution time
+   - \lambda : Maximum energy consumption
+   
+   Ensure:
+   BestCfg : Near optimal configuration
+   
+   1. Cfg(0) = InitSolutionCfg();
+   2. BestCfg = Cfg(0);
+   3. while (T > Tmin) do
+   4. E(i) = PEM(Cfg(i), \rho, \alpha, PorE);
+   5. E(i+1) = NO.SOL;
+   6. while ((E(i+1) == NO.SOL) do
+   7. Cfg(i + 1) = FindNewCfg();
+   8. E(i + 1) = PEM(Cfg(i + 1), \rho, \alpha, PorE);
+   9. end while
+   10. \Delta E = E(i + 1) - E(i);
+   11. if (\Delta E > 0) then
+   12. if (exp(\Delta E / T) > random(0,1)) then
+   13. BestCfg = Cfg(i + 1);
+   14. end if
+   15. else
+   16. BestCfg = Cfg(i + 1);
+   17. end if
+   18. T = \alpha \times T;
+   19. i++;
+   20. end while
+   21. return BestCfg;
```

Table 2. GPU devices used in our experiments

| Architecture | GTX 690 | GT 640 | C2050 | GT430 | GTS250 |
|---|---|---|---|---|---|
| Compute Capability | 3.0 | 3.0 | 2.0 | 2.1 | 1.1 |
| # of Streaming Multi-processors | 8 (SMX) | 2 (SMX) | 14 | 2 | 16 |
| # of Streaming Processors in a SM | 192 | 192 | 32 | 48 | 8 |
| CUDA Cores | 1536 | 384 | 448 | 96 | 128 |
| GPU Clock Rate (GHz) | 1.02 | 0.90 | 1.15 | 1.46 | 1.62 |

| Benchmark | Description | Problem Size | Origin |
|---|---|---|---|
| MatrixMul | Matrix multiplication | 1024×1024, 4096 × 4096 | CUDA SDK |
| BFS | Breadth first search | 1000000 nodes | Rodinia |
| BackProp | Back propagation | 65535 inputs | Rodinia |
| HeartWall | Track the movement of a mouse heart | 488064 | Rodinia |
| Kmeans | A widely used clustering algorithm | 494020 | Rodinia |

### 4.2 Metrics

Assume the measured time and the estimated time for a configuration \(Cfg_i\) are \(mt_i\) and \(et_i\), respectively. The fidelity of a configuration \(Cfg_i\) is defined as \(\frac{\sum fidel_j}{|K|-1}\), where

\(fidel_j = \left\{ \begin{array}{ll} 1 & \text{if } mt_i > mt_j \text{ and } et_i > et_j \\ 0 & \text{if } mt_i > mt_j \text{ and } et_i \le et_j \\ 1 & \text{if } mt_i < mt_j \text{ and } et_i < et_j \\ 0 & \text{if } mt_i < mt_j \text{ and } et_i \ge et_j \\ 1 & \text{if } mt_i = mt_j \text{ and } et_i = et_j \\ 0 & \text{if } mt_i = mt_j \text{ and } et_i \neq et_j \end{array} \right.\)

and \(K\) is the set of configurations. After the fidelity of each sample configuration is calculated, its average is considered as the fidelity of our performance model for a kernel.

### 4.3 Experiments

Fig. 1 shows the fidelity of our proposed performance model for the different benchmarks and the different GPU devices. According to the figure, we found that the average fidelity is maintained at 0.91 on GTX690, and at 0.84 on the GT640. For the “Fermi GPU architecture”, fidelity of our method for Tesla C2050 is 0.78 and for GT430 it is 0.76. On the “G92”, the average fidelity is 0.62. These experiment illustrate that our performance model is more effective on the “Kepler” and the “Fermi” architecture, because of the higher fidelity.

Fig. 2 illustrates the energy model fidelity on “Fermi” and “Kepler”. We found that the average fidelity of our energy model on the GT430 is 0.75 and that on the GT640 is 0.89. The experiment results show that our proposed energy model is able to maintain a higher fidelity on different platform at least 0.77.

Fig. 3 shows the experiment results on GTX690 for a matrix multiplication (4096 × 4096). For the brute force algorithm (BF), we implemented two types of BF. The first one is BF with our proposed performance and energy model (PE model), and the second one is BF without the PE model. For the simulated annealing, we experimented with three annealing rates (\(\alpha\)), 0.3, 0.6, and 0.9, respectively. Further, when our proposed method with SA is compared with BF without the PE model, then we have 52 times speedup of our proposed method.
