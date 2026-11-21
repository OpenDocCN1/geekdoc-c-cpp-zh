# Load balancing

# In this chapter you will:

+   * Learn how to use static and/or dynamic load balancing for improving the execution time of parallel/multicore programs.
+   * Understand the trade-off between extra coordination cost and reduced execution time that different load balancing techniques offer.
+   * Apply divisible load theory techniques to optimally partition the workload to the nodes of a parallel/multicore platform.
+   * Learn how load balancing can be used to split up workload between heterogeneous computing nodes.

# 11.1 Introduction

The idea behind load balancing is to shift workload to computational resources that are underutilized, with the ultimate goal of reducing the overall execution time. A lot of research has been devoted to the topic and this trend continues with grid computing and distributed computation. In the realm of multicore computing, though, the notion of load balancing may seem alien. A typical multicore system consists of identical cores that communicate using a shared memory space. The same holds true for GPUs as well. So an even partitioning of the load amongst available cores should suffice to produce a minimum execution time.

However, this argument is easily countered by the fact that we can have a collection of work items, each with different or unknown computation requirements. In that case an even/equal partitioning would be unfeasible. And to top this, a typical multicore system can employ heterogeneous cores, as shown in Fig. 11.1, even without going outside the boundaries of a single system.

If a distributed memory system is employed as an execution platform, communication overheads can become a serious performance concern. In all, properly partitioning the work load is paramount to maximizing performance. Towards this goal, one has to take into consideration many of the platform (e.g., computational speed) and problem characteristics (e.g., cost of data transmission) as possible. In the following section we will examine both dynamic and static approaches to load balancing. While our coverage is not complete, it is wide enough to allow the reader to make informed decisions about the best design approach for a given problem.