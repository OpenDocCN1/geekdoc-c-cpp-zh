match the number of available compute nodes, making the mapping stage trivial. It is also a possibility that the agglomeration is not homogenous, i.e., the groups are not identical in size, if the execution platform is not homogeneous. The possibilities are endless and are obviously driven by the problem, the data representation, and the execution platform.

# 2.3 Decomposition patterns

The most challenging and at the same time critical part of the design process is arguably the decomposition phase, i.e., determining the parts of the computation that can proceed concurrently. While the task graph approach is the most generic, it does not let developers gain from previous experience. This is where patterns come in. Mattson et al. [47] list a number of decomposition patterns (identified in their book as “algorithm structure design space patterns”) that can cover the basic ways a workload can be decomposed for eventual distribution to the nodes of a parallel/multicore platform. Fig. 2.4 shows the decision tree that leads to one of the six possible patterns.

![](bbox=[0.21, 0.44, 0.85, 0.61])

FIGURE 2.4 Decision tree for the decomposition of an algorithm. The bottom layer lists the possible decomposition patterns.

The two categories of decomposition identified in the previous section, i.e., functional and domain decomposition, are joined by an additional one: data flow decomposition. This category of patterns is applicable when application is supposed to process a stream of data that pass through a number of processing stages. In that sense, it can be regarded as an extension of functional decomposition. The data may follow a predetermined sequence of steps leading to the use of the pipeline pattern, or they may follow irregular patterns as in the case of discrete event simulations, leading to the use of the event-flow decomposition.

The next decision step has to do with the a priori knowledge (or absence of knowledge) of the tasks that need to be executed towards the solution of a problem. A priori knowledge implies the ability to statically partition the jobs at the data or functional level (linear decomposition). In the opposite situation, run-time partitioning has to be utilized.