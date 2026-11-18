
achieved by adaptive processor allocation. The proposed adaptive processor allocation methods in [18] dramatically determine the number of processors to allocate just before job execution according to the amount of current available resources and job queue information. In [19][20], Srinivasan et al. proposed a schedule-time aggressive fair-share strategy for moldable jobs, which adopts a profile-based allocation scheme. This strategy thus needs to have the knowledge of job execution time.

Scheduling jobs with deadline is an important issue in many fields, such as real-time systems, and thus there are many research works in the literature discussing related problems [21][22][23]. Earliest-Deadline-First (EDF) [24] has been one of the most commonly used heuristics for scheduling jobs with deadline. Another popular heuristic, called Least-Laxity-First (LLF), was used in [23] for scheduling jobs with deadline in distributed systems. As parallel job scheduling is concerned, most of the related work with deadline deals with rigid jobs. Few attention has been paid on moldable jobs with deadline. In [25], Saule et al. proposed a moldable EDF method to schedule parallel jobs with deadline using the well-known Earliest Deadline First (EDF) heuristic. However, deadline is not the focus in [25] and the moldable EDF method was actually proposed to deal with optimizing the stretch of moldable jobs without deadline. In [30], three online scheduling approaches were proposed to deal with scheduling moldable jobs with deadline. In the experimental results presented in this paper, our new approaches can outperform the methods in [30] significantly in different performance metrics.

## 3 Online Scheduling of Moldable Jobs with Deadline

The flexibility in parallelism of moldable jobs opens new possibilities and raises new issues for scheduling jobs to meet their deadline. This section explores such issues and presents two dynamic scheduling approaches for online moldable jobs with deadline. The two approaches differ in how they backfill the jobs in queue. There are in general two important parts when scheduling moldable jobs with deadline, waiting queue sequencing policies and processor allocation mechanisms. In this paper, we focus on the processor allocation mechanism and adopt the EDF policy for waiting queue sequencing. In this study, we assume that the information of required execution time of a moldable job with different number of processors is available. Such assumption is common in parallel job scheduling research work, such as [14][15][17]. Moreover, some research work has developed mechanisms for systems to automatically generate execution time predictions of jobs [27]. In addition, jobs are assumed not to be preempted or suspended once their execution start. Each job is moldable and has a deadline specified by the user upon job submission.

This section discusses the three approaches in [30] and presents two new dynamic scheduling approaches for moldable jobs with deadline. These approaches are designed in a flexible way which allows them to cooperate with different waiting queue sequencing policies, such as Earliest Deadline First (EDF) [25], Least Laxity First (LLF) [28], and Shortest Job First (SJF) [29]. When jobs are submitted to the waiting queue, they are sorted in a non-increasing order of their priorities which are determined by the above waiting queue sequencing policies. The scheduling activities will occur on two types of system events: job-submission and job-finish. A job-submission event occurs when a user submits a new job into the waiting queue, while a job-finish event indicates that some running job finishes its execution and releases the resources used by it. On such events, the job scheduler repeatedly tries to allocate each job according to the sequence in queue. Each time the scheduler gets the first job in queue and then checks whether the first job can meet the deadline with currently available processors or not. If not, the scheduler can take different actions to deal with the situation, leading to different scheduling approaches.

In the Algorithm 1 in [30], if the first job cannot meet the deadline with currently available processors, it is simply discarded and marked as missed before the scheduler proceeds to the next job in queue. However, it is possible that a job cannot meet the deadline under currently available processors, but would be able to meet deadline later because more processors become available due to resource release by currently running jobs. Taking this into consideration, the Algorithm 2 in [30] keeps the first job in queue for later re-checking when it cannot meet the deadline at the moment and proceeds to handle subsequent jobs in queue. The first job will be re-considered in the future scheduling activities when some running jobs finish and release occupied resources. The arrangement in the Algorithm 2 in [30] allows out-of-order execution and has the potential to improve resource utilization.

However, out-of-order execution runs the risk of raising the probability of missing deadline for the first job. Therefore, the Algorithm 3 in [30] is a compromise between the Algorithms 1 and 2. In the Algorithm 3, when the first job cannot meet the deadline with currently available processors, the scheduler will check whether future resource releases by currently running jobs would allow the job to meet its deadline. If yes, the first job would be kept in queue. However, unlike in the Algorithm 2, out-of-order execution is not allowed in this approach in order to ensure that the first job can meet the deadline finally. On the other hand, if the result of the checking is no, the first job would be simply deleted just like in the Algorithm 1.

Although the experimental results in [30] indicate that the Algorithm 3 in general can achieve the lowest deadline miss rate and the shortest average turnaround time among the three proposed approaches, it has a potential drawback of reduced resource utilization since out-of-order execution is not allowed in order to ensure that the blocked first job in queue can meet the deadline finally. In the following, we propose two new scheduling approaches which aim to remedy such potential drawback of the Algorithm 3 in [30] by adopting backfilling mechanisms. The backfilling mechanisms are used to allow a certain degree of out-of-order execution for increasing resource utilization while retaining the good property of the Algorithm 3 in [30] which prevents the blocked first job in queue from missing its deadline. The two new approaches differ in how they backfill the jobs in queue when necessary.

The first scheduling approach proposed in this paper, called Backfilling when Exclusive in Time (BET), allows out-of-order execution by backfilling the waiting jobs in queue, starting from the second job, only when the backfilled jobs are expected to finish before the start of the blocked first job in queue. For the second scheduling approach, called Backfilling when Exclusive in Space (BES), the scheduler would backfill the waiting jobs in queue, starting from the second job, only when the required processors of the backfilled jobs do not overlap the reserved processors for the blocked first job in queue. Figure 1 shows an illustrative example indicating that our new approach, BET, has potential to allow more jobs for meeting their deadline than the approach, Algorithm 3, proposed in [30]. Figures 2 and 3 compare the two scheduling approaches proposed in this paper. The two illustrative examples show that the relative performance of BET and BES largely depends on the workload conditions. BES allows more jobs for meeting their deadline in Figure 2, while BET achieves lower deadline miss rate in Figure 3. Further evaluation and comparison of BET and BES will be presented in the next section with a series of simulation experiments.

![](img/207b1156b3e1975e9436d1783250becc_1821_0.png)

| | Runtime | Deadline |
|---|---|---|
| A | 12220 | 7098 |
| B | 8560 | 6472 |
| C | 430 | 304 |
| D | 79560 | 7953 |

![](img/207b1156b3e1975e9436d1783250becc_1821_1.png)

| | Runtime | Deadline |
|---|---|---|
| A | 12220 | 7098 |
| B | 8560 | 6472 |
| C | 430 | 304 |
| D | 9560 | 7953 |

Fig. 1. An example comparing the Algorithm 3 in [30] and BET; (a) Algorithm 3 (b) BET

![](img/207b1156b3e1975e9436d1783250becc_1821_2.png)

| | Runtime | Deadline |
|---|---|---|
| A | 5738 | 2425 |
| B | 5810 | 3782 |
| C | 783 | 964 |
| D | 5828 | 1246 |

![](img/207b1156b3e1975e9436d1783250becc_1821_3.png)

| | Runtime | Deadline |
|---|---|---|
| A | 5738 | 2425 |
| B | 5810 | 3782 |
| C | 733 | 964 |
| D | 5826 | 1246 |

Fig. 2. An example comparing BET and BES (a) BET (b) BES
