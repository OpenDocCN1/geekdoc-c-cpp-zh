heterogeneous clusters in related works. However, scheduling algorithms mentioned above still can't perform well due to the heterogeneously of the clusters.

In this chapter, we will point out potential problems for running MapReduce application in heterogeneous clusters with an unmodified MapReduce task scheduler. And then introduce the proposed scheduling policy in detail.

| Map Task | M1: Execute | | M2: Reorder |
|---|---|---|---|
| 0 | 0.33 | 0.5 | 0.66 | 1 |
| Reduce Task | R1: Copy | R2: Order | R3: Merge |

Fig. 2: Fine-grained progress score in Hadoop

# 3.1 Overview

To get the best effort of the heterogeneous cluster, we should never use the unmodified, traditional task scheduling policy. This is mainly because the original version of task scheduler will mark relatively slower tasks as straggler tasks and raise extra tasks called backup tasks during job running. In this case, heterogeneous clusters have to execute extra tasks in order to finish the job in time, and it may drained heterogeneous clusters' computation capacity because of executing too much useless backup tasks. According to related works, a straggler task executing by original task scheduler will be speculative executed if it is 20 percent slower than average progress score.

In order to get the best use of a cluster's computation capacity, we have to make slower nodes co-operating with faster nodes. Furthermore, reduce the number of speculative execution will help the cluster to get better utilization. When the job is going to be finished, preventing to dispatch tasks into slower node can also reduce the job executing time.

Figure 3a presented a heterogeneous running without speculative execution. It shows that job end time has been delayed due to unfinished tasks in slower nodes.

Then, we turn on the functionality of speculative execution and looking for a shorter execution time. However, the cluster got lower performance due to misbehaved and unnecessary backup tasks. In Figure 3b, tasks running in slower nodes are examined and marked as straggler tasks after sixty seconds from task submission. Then, the task scheduler will put backup tasks in the backup task queue, and waiting for the next idle task tracker asking for the job.

By the time backup tasks (which marked with slashes) finished their tasks, the straggler tasks were doomed to be canceled, and vice versa. That means, wasted task executions are always accompany with speculative execution. And with miss behaved straggler detection, the probability of wasting task execution are dramatically increased.

With our heterogeneous capable task scheduling policy plus enhanced phase switcher to no-delay phase will shows an idealized scheduling sequence that can get full utilization of a heterogeneous cluster and minimized the job execution time. We