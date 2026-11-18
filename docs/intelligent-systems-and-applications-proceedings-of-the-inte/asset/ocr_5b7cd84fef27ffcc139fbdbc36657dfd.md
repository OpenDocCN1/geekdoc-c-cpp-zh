![](bbox=[0.156, 0.083, 0.453, 0.208])

# (a) IDP without phase2

![](bbox=[0.547, 0.083, 0.844, 0.208])

# (b) IDP

![](bbox=[0.305, 0.234, 0.695, 0.352])

# (c) DDP

# Fig. 1. The scalability of fixed number of nodes.

of nodes, and the other with fixed number of nodes and increasing amount of data. Meanwhile, we also compare the results of IDP without Phase 2 as well as DDP[1].

Figure 1 shows the scalability with fixed number of nodes. All the environment can achieve linear scalability. We could notice that when data size increase, the performance difference between the environments can be easily observed. We can also see that in Figure 1(a) and 1(b), as data size getting higher, the execution time of environment 1 can be more faster than others, meanwhile the performance of environment 3 can be very similar to environment 1. The reason is that when we have three different number of cores in our cluster, the second one will not have significance influence to the performance; in other words, only the best and the worst machine play a decisive role in the whole cluster. In addition, the difference between Figure 1(a) and 1(b) is having phase2 or not. Comparing to Figure 1(a), while the IDP implement phase2, the good performance can be easily seen in Figure 1(b). Also, we could notice an interesting phenomenon in Figure 1(c), when data size getting bigger and bigger, the range of execution time is wider than small size of data. We speculate that when data size getting bigger, the probability of job failure will getting higher as well. However, the replication of data block has been set as one. In this case, when job or DataNode failure, the NameNode will re-schedule the fail job to process the certain data block again. NameNode do not have other replication to be re-executed by task. Under this circumstance, the mechanism of trying again will be executed till the job finish its work or NameNode kill this job. Figure 2 shows the scalability with a fixed size of input data. Again both environment 1, 2 and 3 can achieve good scalability. As the number of node increase, the execution time