# 2. Inter-Node Fragmentation:

In Fig. 1b, when a user wants to execute a 192-core job, he needs four computing nodes, where each node has 48 cores. Before running this large job, we must wait for other computing nodes to finish their existing jobs, illustrated by the existing jobs in Fig. 1b. Each job has a different termination time, so some nodes must wait for others to get ready. While waiting, those unused resources, which are illustrated by the white areas in Fig. 1b, are referred to as “inter-node fragmentation”.

![](bbox=[0.153, 0.223, 0.903, 0.443])

Fig. 1. Example to give information about the (a) Intra-Node Fragmentation (b) Inter-Node Fragmentation

Users are not able to give information about the total computation times of their jobs in most HPC systems. Therefore, inter-node fragmentation is difficult to utilize because job termination times are not easy to predict. If we attempt to improve resource utilization by assigning new jobs to these resource fragments, we may have to terminate these new jobs before completion so that the 192-core job may be computed. On the other hand, if these new jobs are not terminated, the 192-core job may wait for a long time, delaying inter-node fragmentation but not solving the problem.

To improve resource utilization, we need to exploit resource fragments. Applications with the following three properties are suitable for resource fragment assignment.

+   1. Allow to be terminated at any time: The application’s jobs can handle sudden termination by methods such as being able to recover from interruptions or recording the results during execution.
+   2. Require significant computing resources but not having a strict deadline: For example, if we want to analyze Connect6 opening positions, we do not really have a deadline, but we do need a lot of computing resources.
+   3. Reduce the cost: If we offer these resource fragments to users at a lower price, we can increase their incentive to use the HPC system. On the other hand, people who are already using the HPC system might also continue doing so at a reduced cost.

Many applications fit these three properties, such as Connect6 opening book generation [2], other computer game analyses, and BOINC projects [3-4]. These applications can use resource fragments well and therefore the costs of using HPC can be