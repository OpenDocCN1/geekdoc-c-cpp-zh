# 2.2 The PCAM methodology

PCAM stands for partitioning, communication, agglomeration, and mapping, and it is a four-step process for the design of parallel programs that was popularized by Ian Foster in his 1995 book [26]. Foster's book remains the definitive resource for understanding and properly applying PCAM. The core ideas of PCAM are still relevant today, even for multicore platforms.

The steps are as follows:

+   1. Partitioning: The first step involves the breakup of the computation in as many independent pieces as possible. This step brings out the parallelism – if it exists – in the algorithm. The granularity of the pieces is application-specific. The breakup can be function-oriented, i.e., separate the different steps that take place (called functional decomposition), or data-oriented, i.e., split the data that are to be processed (called domain or data decomposition). A rule of thumb is that the number of pieces should be one to two orders of magnitude bigger than the number of compute nodes available. This allows more flexibility in the steps that follow.

+   2. Communication: Ideally, the tasks that result from the breakup of the previous step are totally independent. However, it is usually the case that the tasks have interdependencies: for one to start, another one has to complete, etc. This dependence may include the passing of data: communication. In this step, the volume of data that need to be communicated between the tasks is determined. The combination of the first two steps results in the creation of the task dependency graph, with nodes representing tasks and edges representing communication volume.

+   3. Agglomeration: Communication is hampering parallel computation. We can reduce it or eliminate it by grouping tasks together. Each group will be ultimately assigned to a single computational node, which means communication within the group is eliminated. The number of groups produced at this stage should be as a rule-of-thumb one order of magnitude bigger than the number of compute nodes available.

+   4. Mapping: For the application to execute, the task groups produced by the third step must be assigned/mapped to the available nodes. The objectives that need to be achieved at this stage are to: (a) load balance the nodes, i.e., they should all have more or less the same amount of work to do as measured by execution time, and (b) reduce communication overhead even further by mapping groups with expensive data exchange between them to the same nodes: communication over shared memory is virtually free.

How each of the steps can be performed is application-dependent. Furthermore, it is known that the mapping step is an NP-complete problem, which means that in