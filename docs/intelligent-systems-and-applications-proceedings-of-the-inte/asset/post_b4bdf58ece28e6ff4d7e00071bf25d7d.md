
want to use as many cores as possible, and C wants to use 50 cores. We use the “max-min fairness algorithm” [13–14] to assign resources, which tries to select the unassigned user that is currently using the least number of cores and assign resources to that user. In this example, A is selected first. A will be assigned 22 (90 / 4) = 22 cores according to the weight ratio, but only 20 cores are needed, so A is assigned 20 cores. Next, we select C, who will be assigned 46 (70 / 3) = 23, 23 x 2 = 46 cores, while 50 cores are needed. Finally, B is assigned the remaining 24 cores.

## 2. Different Jobs of a Single User

In order to assign resources fairly, the MJ system assigns equal resources to each job of the user. For example, we assume that User B has two jobs, Job A and Job B. The resources assigned to User B are 24 cores, Job A want to use 20 cores and Job B want to use cores as many as possible. We also use “max-min fairness algorithm” to assign resources. First, we select Job A. While Job A requires 20 cores, it will be assigned 12 (24 / 2) = 12 cores. Job B is then assigned the remaining 12 cores.

## 4 Experiments

For our experiments, we ran a series of simulated jobs on a small-scale HPC system, comprised of our MJ system and the ALPS LSF system. The LSF system acts as the normal system for our experiments. The simulated jobs were derived from the observed work load of the 384-cpu job queue on the ALPS over the period of an entire day. Because the total core of 384cpu job queue is 3840 cores and the total core in our experiment is 96 cores, we scale down the number of cores of each job in accordance with the proportion of the total number of cores. For example, a 256-core job is simulated as a 6-core job. We also reduce the running time by a factor of 100. The simulated jobs are shown in Table 1. The machines used in our experiments are equipped with two AMD Opteron 6174 CPU and 128GB RAM.

| ID | Cores | Start time (s) | run time (s) | ID | Cores | Start time (s) | run time (s) |
|---|---|---|---|---|---|---|---|
| 1 | 256 | 0 | 805 | 1 | 6 | 0 | 8 |
| 2 | 256 | 0 | 12563 | 2 | 6 | 0 | 126 |
| 3 | 256 | 0 | 27852 | 3 | 6 | 0 | 279 |
| 4 | 256 | 0 | 15107 | 4 | 6 | 0 | 151 |
| 5 | 256 | 6599 | 43760 | 5 | 6 | 66 | 438 |
| 6 | 256 | 12684 | 52669 | 6 | 6 | 127 | 527 |
| 7 | 256 | 27972 | 9290 | 7 | 6 | 280 | 93 |
| 8 | 256 | 41748 | 45527 | 8 | 6 | 417 | 455 |
| 9 | 250 | 50419 | 426 | 9 | 6 | 504 | 4 |
| 10 | 250 | 50905 | 36370 | 10 | 6 | 509 | 364 |
| 11 | 250 | 65415 | 21860 | 11 | 6 | 654 | 219 |
| 12 | 250 | 66438 | 20837 | 12 | 6 | 664 | 208 |

The simulated jobs that were sent to the LSF system are as listed in Table 1b. There were two kinds of simulated jobs for the MJ system. The first kind uses 1 core for 6 seconds, while the second kinds uses 1 core for 36 seconds. Since our simulated job times were reduced by a factor of 1/100, the 1 core, 6 second job can be thought of as a simulation for a 1 core, 600 second job. Similarly, the 1 core, 36 second job can be thought of as a simulation for a 1 core, 3600 second job. Therefore, we will refer to 1 core, 6 second jobs as 10 minute jobs and 1 core, 36 second jobs as 60 minute jobs for the remainder of this section.

In Fig. 4 and Fig. 5, the orange areas which are labeled as “LSF system jobs” refer to the computing resources that were used by the LSF system. Likewise, the blue areas refer to the computing resources used by the MJ system, while the red areas refer to unused computing resources. Computing resources may be unused because of two reasons. The amount of computing resources used by a MJ job that was terminated before completion is viewed as unused because no useful results were obtained by these consumed computing resources. Also, when the MJ system swaps, there will often be a delay, during which there will be unused resources.

In Fig. 4a, the simulated jobs running on the LSF system uses an average of 20.27% of all computing resources. With the MJ system assigning 10 minute jobs, the overall average resource usage is 99.73%, which we can also think of as the ratio between the areas drawn in orange and blue and the total area of graph over time. As described earlier, a certain number of jobs may be terminated before completion for the MJ system. 99.37% of all MJ jobs were able to execute completely. In Fig. 4b, the simulated jobs running on the LSF system uses an average of 20.3% of all computing resources. With the MJ system assigning 60 minute jobs, the overall average resource usage is 99.31%. 96.18% of all MJ jobs were able to execute completely.

![](img/207b1156b3e1975e9436d1783250becc_1772_0.png)

Fig. 4. Resource Utilization (a) use 10 minute jobs (b) use 60 minute jobs

In Fig. 5, we increased the number of cores of jobs used on the LSF system from 6 to 24. In Fig. 5a, the simulated jobs running on the LSF system uses an average of 81.96% of all computing resources. With the MJ system assigning 10 minute jobs, the overall average resource usage is 99.23%. 89.53% of all MJ jobs were able to execute completely. In Fig. 5b, the simulated jobs running on the LSF system uses an average of 81.41% of all computing resources. With the MJ system assigning 60 minute jobs, the overall average resource usage is 97.06%. 54.25% of all MJ jobs were able to execute completely.

![](img/207b1156b3e1975e9436d1783250becc_1773_0.png)

From the above experiments, we can see that after applying the MJ system to the HPC test environment, we may achieve a resource usage of 97.06% for 60 minute jobs on the MJ system, or a higher resource usage of 99.23% if the relatively shorter 10 minute jobs are used.

As mentioned earlier, jobs may be terminated before completion by the MJ system. Assuming the rate of termination is constant, if the job lengths for the MJ system are longer, the number of jobs that can be completed in the same amount of time will be lower. This phenomenon can be observed in Fig. 5, where the job completion rate for 10 minute jobs is 89.53%, and 60 minute jobs is 54.25%. This result shows that short jobs are more suitable for the MJ system, achieving a higher job completion rate.

Therefore, using shorter jobs for the MJ system allows the overall computing resource to reach 99.23%, while allowing job completion to reach 89.53%, effectively solving the resource fragment problem.

## 5 Conclusion

In this paper, we propose a high-performance computing system, the “MJ system”, which is a malleable job scheduling system that maximizes resource utilization by allocating unused resource fragments for malleable jobs. The resource utilization of shorter jobs is better than longer jobs. Using shorter jobs for the MJ system allows the overall computing resource to reach 99.23%, while allowing job completion to reach 89.53%. This effectively solves the resource fragment problem.

Resource fragments may then be offered at a lower price. Users who wish to use this system can decrease their costs, while the system provider can increase the profit of their system.

For future work, some users may need more flexible scheduling methods, like assigning the resources by priority, not by weight, so that users who pay more money can be guaranteed all the resources required. Secondly, the current way for users to implement the CM is to use the sample we provided. We want to design a framework for CMs to allow for easier implementation.

## Acknowledgement

The authors would like to thank Ministry of Science and Technology of the Republic of China (Taiwan) for financial support of this research under the contract numbers NSC 102-2221-E-009-069-MY2 and 102-2221-E-009-080-MY2, and the National Center for High-performance Computing (NCHC) for computer time and facilities.

## 6 Reference

- 1. Kale, Laxmikant V., Sameer Kumar, and Jayant DeSouza.: A Malleable-Job System for Timeshared Parallel Machines. In: Cluster Computing and the Grid, 2002, pp. 230-230. 2nd IEEE/ACM International Symposium, IEEE. (2002)
- 2. I-Chen Wu, H.-H. Lin, P.-H. Lin, D.-J. Sun, Y.-C. Chan and B.-T. Chen: Job-Level Proof-Number Search for Connect6. In: The International Conference on Computers and Games 2010 (CG'2010), Kanazawa, Japan (2010)
- 3. A. Coulour, David F.: BOING: A system for public-resource computing and storage. In: Grid Computing, 2004, pp. 4-10. Proceedings. Fifth IEEE/ACM International Workshop, IEEE (2004)
- 4. BOINC website, http://boinc.berkeley.edu/
- 5. I-Chen Wu, Ching-Ping Chen, Ping-Hung Lin, Guo-Zhan Huang, Lung-Ping Chen, Der-Johng Sun, Yi-Chih Chan, and Hsin-Yun Tsou: A Volunteer-computing-based grid environment for Connect6 applications. In: Computational Science and Engineering 2009, pp. 110-117. CSE'09. International Conference, IEEE (2009)
- 6. I-Chen, Wu, et al.: Connect6. In: ICGA, 2005. 28: pp. 234-241. (2005)
- 7. I-Chen Wu, Hung-Hsuan Lin, Der-Johng Sun, Kuo-Yuan Kao, Ping-Hung Lin, Yi-Chih Chan, and Po-Ting Chen: Job-Level Proof Number Search. In: the IEEE Transactions on Computational Intelligence and AI in Games 2013 (SCI 2013), Vol. 5, No. 1, pp. 44-56. (2013)
- 8. Ting-Han, Wei, I-Chen, Wu, et al.: Job-Level Algorithms for Connect6 Opening Position Analysis. In: ICAI Computer Games Workshop 2014, Prague, Czech Republic. (2014)
- 9. Yu-Wei, Chen: The Study of the Broker in a Volunteer Computing System for Computer Games. In: Master thesis, Department of Computer Science, NCTU. (2011)
- 10. Shang-Yu, Han: The Study of the Worker in a Volunteer Computing System for Computer Games. Master thesis, Department of Computer Science, NCTU. (2011)
- 11. Zhou, Songnian: LSF: Load Sharing in Large Heterogeneous Distributed Systems. In: Workshop on Cluster Computing. (1992)
- 12. J., Wang, S., Zhou, K., Ahmed, W., Long: LSBATCH: a distributed load sharing batch system Technical Report CSRI-286, Computer Systems Research Institute, University of Toronto. (1993)
- 13. Le Boudec, Jean-Yves: Rate adaptation, congestion control and fairness: A tutorial. Web page, November (2005)
- 14. Ghodsi, Ali, et al.: Choosy: Max-min fair sharing for datacenter jobs with constraints. In: Proceedings of the 8th ACM European Conference on Computer Systems. ACM. (2013)
