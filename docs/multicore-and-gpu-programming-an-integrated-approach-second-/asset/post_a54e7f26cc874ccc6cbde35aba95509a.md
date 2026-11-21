
to either guide partitioning decisions or even allow performance estimation at an abstract level.

## 11.3.4 Summary – short literature review

The three-stage process outlined above can provide elegant closed-form solutions that can guide the design of both parallel software and hardware. It is not uncommon in DLT literature to encounter optimal arrangement theorems where the authors derive the optimal hardware configuration in regard to the examined application or setting [54,57]. These typically come in the form of how to pair communication and computation resources.

However, this three-stage process is not rigid. It is possible that the outcome of the modeling and communication configuration phases does not allow the derivation of analytical solutions. In such cases, researchers have resorted to linear programming [12,28], genetic algorithms [11], or other heuristics [37] in order to get the desired partitioning and operations schedules.

Fig. 11.13 puts into perspective samples of DLT domain publications, relative to the design choices outlined above.

Recent research efforts have focused, apart from the ever growing set of applications targeted, on the following key areas:

- (a) **Non-linear cost functions:** A number of applications, including classical problems such as, e.g., matrix multiplication or sorting, do not conform to a linear or an affine cost model. Expanding the DLT framework to cover these cases can significantly enhance the impact of the methodology.

- (b) **Multiple load-originating nodes:** A typical characteristic in networking, but also in parallel file systems, is that data may reside in disjoint nodes. Taking into account this platform characteristic changes significantly how load distribution should be conducted, which is a very significant performance parameter.

- (c) **Processing of multiple loads:** Computing clouds and high-performance computing facilities employ job queues in order to perform long-term scheduling. Processing multiple loads is a different problem than processing a single one, needing to take into consideration, among other things, resource consumption and node release times, i.e., when machines become free to process something new.

Beaumont et al. have shown in [19] that non-linear cost functions present a problem for parallel execution, especially in the context of a map-reduce pattern. The reduction phase, which is typically less amenable to parallelization than mapping, can negate any gains that the parallel execution of the mapping phase may yield. Beaumont et al. show that problems can be overcome by replicating data, e.g., sending “augmented” datasets to the compute nodes. This effectively shifts the burden from computation to communication.

One of the first breakthroughs came from Hung and Robertazzi [35], who were able to use quadratic and power-of-x computational cost models for multi- and single-

| Architecture | Load Origin Nodes | Cost Model | Result Coll. | Task Type | Commun. Model | Installable Modules | Solution Approach | Comments, Reference |
|---|---|---|---|---|---|---|---|---|
| Single level tree | Single | Affine | Yes | Stream | 1-Port N-Port | Multiple | Closed-form & heuristic | Image registration [12] |
| Multi-level tree | Single | Non-Linear | Yes | Block | 1-Port N-Port | Single | Closed Form | Image processing [35] |
| Arbitrary | Multiple | Linear | No | Stream | 1-Port | Multiple | Queueing Theory | Multiple LONs, graph partitioning [39] |
| Single level tree | Single | 2nd order | No | Stream | 1-Port | Single | Closed-form approximation | Hough transform, HMM [54] |
| Cluster | Multiple | Linear | No | Block | N-Port | Single | Linear Prog. | Map-reduce [28] |
| Homogeneous cluster | Multiple | Affine | Yes | Block | 1-Port | Single | Linear Prog. | Map-reduce [38] |
| Single level tree | Single | Linear | No | Block | 1-Port | Single Multiple | Linear Prog. | Multiple loads [33] |
| Single level tree | Single | 3rd order | Yes | Block | N-Port | Single | Closed Form | Matrix Multiplication [15] |
| Arbitrary | Multiple | Linear | No | Block | N-Port | Multiple | Heuristic | Cloud scheduling [41] |
| Single level tree | Single | Affine | No | Block | 1-Port | Multiple | Mixed Int. Linear Pr. | Hetero. hierarchical memory systems [46] |

FIGURE 11.13 Samples of DLT bibliography, in reference to key problem modeling factors.

level trees, respectively. Suresh et al. [54] were able to prove “optimal sequencing”13 and “optimal arrangement”14 theorems for partitioning a second-order cost workload on a single-level tree. Suresh et al. used a 1-port configuration and stream-type tasks to derive closed-form approximations under certain problem assumptions. Also in [15] third-order cost workload, namely matrix multiplication, was solved in a closed form for a single-level tree of heterogeneous machines, including accelerators.

Ilie and Sousa propose in [36] a two-phase scheduling algorithm consisting of an initial benchmarking phase called “initialization phase,” which serves to calculate the cost models, and a second processing phase, called the “iterative phase.” During the initialization phase the load is equally partitioned among the available machines. Upon termination, the measured execution times are used to establish cost models that are applied and refined during subsequent executions (iterative phase). A major novelty of their work is the use of continuous generic cost functions that combine both communication and computation costs.

In [39] the authors study two scheduling strategies that partition the graph representing the network joining sources (a.k.a. load-originating nodes (LONs)) and sinks (workers) into disjoint subgraphs. A limitation of the proposed strategies is that each of the sources carries a separate, disjoint queue of individual loads. This hinders their application in the case of parallel file systems or in cases where the sources share a load. The same limitation applies to the work presented in [59], where the authors suggest three resource-aware scheduling schemes that implicitly use multiple installations to process the loads present at the sources under deadline considerations. The size of the installations is dictated by the buffer space available in the workers at any given time.

Multiple LONs have been also examined in the context of map-reduce computations. Gu et al. [28] use linear programming to calculate how the input data resident at multiple LONs should be partitioned among “mapper” nodes (i.e., nodes that perform the mapping phase). Berlinska and Drozdowski [38] use a homogeneous computation with varying communication costs model to propose two heuristic methods for the load partitioning in a map-reduce context, but without using multiple LONs. The timing constraints produced, involving both the mapping and reduction phases, are solved with a linear programming solver.

The processing of multiple loads that are enqueued at a single LON is the subject of work by Hu and Veeravalli in [33]. Hu and Veeravalli propose static and dynamic scheduling strategies that differ in how the release of a node from a previous assignment is detected. In the static strategy, the release times are assumed to be known a priori, while in the dynamic strategy the workers signal the LON upon finishing their work. The dynamic strategy resorts to multiple installations to be able to incorporate newly released nodes into the working set for a job.

Hu and Veeravalli have also worked on the joined scheduling of divisible and indivisible (i.e., sequential) loads on clusters [34] by proposing a heuristic algorithm called hybrid load scheduling (HMS). HMS tries to fill in the “gaps” (i.e., time periods of idleness) left over from the computation of the indivisible tasks that are scheduled first, with divisible loads. A similar “greedy” approach to scheduling multiple loads on a multi-cloud system is proposed in [41], where the finishing times of nodes are used to derive a multi-installment/multi-phase partitioning heuristic.

Finally, DLT has also been used to optimize the time and energy consumption in the processing of a load by a heterogeneous system organized as a single level tree.
