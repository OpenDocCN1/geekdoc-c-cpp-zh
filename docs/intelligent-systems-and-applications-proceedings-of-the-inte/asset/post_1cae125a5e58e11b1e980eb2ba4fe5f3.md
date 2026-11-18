
$R = \frac{SlowerNodeSpeed}{FasterNodeSpeed} = \frac{FasterNodeTaskExecutionTime}{SlowerNodeTaskExecutionTime}, 0 < R < 1$ (6)

In JobQueueTaskScheduler, the default task scheduler in Hadoop, there are at most half of the nodes can execute the backup task at the same time, in our assumption, we disable and ignore the limitation of the concurrent speculative execution. That is, for all task trackers with idle slot can execute the backup task without limitation.

| Parameters | Faster nodes | Slower nodes |
| :--- | :--- | :--- |
| Sub-cluster number | \(N_f\) | \(N_s\) |
| Computing Nodes | \(F_i\) to \(F_{N_f}\) | \(S_i\) to \(S_{N_s}\) |
| Slot/Thread/Worker Per Node | \(Slot_f\) | \(Slot_s\) |
| Time per Chunk | \(T_f\) | \(T_s\) |
| Speed Ratio (\(R\)) | \(T_f/T_s\), range (0.1) | |
| Task Priority | Backup Task > Normal Task | |
| Concurrent Speculative Execution Ratio | 1, which means no upper bound | |
| Time to Task End | \(TTE_{Fnode,slot}\) | \(TTE_{Snode,slot}\) |

**Co-Operating Phase.** At job start, we intent to make two sub-clusters cooperate with each other. In this co-operating phase, the original version of speculative execution has been disabled. Thus, both faster task trackers and slower task trackers can ask the job tracker for further tasks when they have vacant slots. However, without speculative execution mechanism, the clusters are unable to handle with real stragglers and node failure. Also, the job may be delayed due to miss dispatching final tasks onto slower task trackers. In order to solve the problems, we have to switch the policy into next phase.

**Phase Switcher.** Before introducing the phase switcher, we have to talk about the timing to fire up the switcher. For most of MapReduce jobs, a job is combined with many tasks with almost the same workloads. Thus, the total workload of the job is:

JobTotalWorkload = JobTasks × JobTaskWorkload (7)

A MapReduce cluster is built with several task trackers. For each type of task tracker has its own working threads (so called working slots or task runners)

![](img/207b1156b3e1975e9436d1783250becc_457_0.png)

settings. A MapReduce cluster's concurrent executing capacity is:

ConcurrentExecutionCapacity = Nj x Slot x Speed + Nj x Slot x Speed_i (8)

After dividing the total workload with the executing capacity, we can get a minimum execution time for the very job. We named this time with MinimumTimeJobEnd, and it is easy to understand that there will never exist a task scheduler can finish the job before MinimumTimeJobEnd. In this case, for those tasks can be finished on and before MinimumTimeJobEnd are safe to dispatch to slower nodes. And for those tasks have the task end time after MinimumTimeJobEnd should not be dispatched. So, we can set the Trigger time with:

TriggerTime = MinimumTimeJobEnd - Ts (9)

After activate this switcher, slower nodes will retire from this job after exceed the task execution upper bound. With co-operating policy plus phase switcher, job end time will never exceed the original scheduling policy. However, in some cases, jobs applied with co-operating policy plus phase switcher will not be finished in the minimum time for that job can be done. In these cases, execution capacities of these slower nodes are usually much larger than faster nodes. This situation leads to a relatively short MinimumTimeJobEnd, and made the slower task tracker execution upper bound too small. Therefore, slower task trackers retired much earlier than expected and remaining fast trackers have to execute all of the remaining tasks before job end. Therefore, we have to do some refinements to the slower task tracker execution upper bound for a much reasonable value, preventing slow task trackers retire too early. In practical, the Enhanced Phase Switcher finds shortest Job End Time using a numerical based simulation. When the task exceed MinimumTimeJobEnd. The job tracker dispatch tasks to slower task trackers only if the task execution can shorten the job execution time.

**No-Delay Phase.** After the phase switcher fired up, there should have no tasks running on slower nodes. In this situation, the original mechanism for checking stragglers can be used again because of the task trackers become homogeneous again.

## 4 Performance evaluation

### 4.1 Experiment design

A series of experiments were performed to verify the effectiveness of proposed scheduling policy. Execution time was measured as a function of parameters enlisted in Table 2, which was passed into our emulator with totally 1296 different cases. For each case, a job with 4096 uniformed tasks was emulated by the emulator.

| Parameters | Value |
| --- | --- |
| Faster Nodes | 8, 16, 32, 64 |
| Faster Node Workers | 4, 8, 16 |
| Faster Node Worker Speed | 100 |
| Slower Nodes | 8, 16, 32, 64 |
| Slower Node Workers | 4, 8, 16 |
| Slower Node Worker Speed | 10 to 90, step 10 |

### 4.2 Emulation results

In this section, we make the slower task tracker configuration as constants, presenting the improvements after using our scheduling policy.

According to Figure 5 and 6. We can observed that: the more processing capacity occupied by slower nodes, the more improvements the cluster enhance.

## 5 Conclusions

In this paper, we point out the potential problems of running a MapReduce application in a heterogeneous cluster. We also present a scheduling policy for running MapReduce job in unbalanced, heterogeneous clusters without unexpected task delay due to tasks miss dispatched to slower nodes. According to our emulation result, for those heterogeneous clusters with relatively higher computation capacities in slower nodes may have higher performance improvements over the job execution period.

The core concept in our scheduling policy is quite different to existing researches, and may have the chance to combine with these mechanism for better performance. For a more universal usage, remote execution problem for data duplication in the Distributed File System should taking into consideration.

![](img/207b1156b3e1975e9436d1783250becc_460_0.png)

Fig. 5: 32 slower nodes with 4 workers on each slower node

![](img/207b1156b3e1975e9436d1783250becc_460_1.png)

Fig. 6: 16 slower nodes with 4 workers on each slower node

## Acknowledgements

We gratefully acknowledge the National Science Council of Taiwan for their support of this project under grant numbers NSC 101-2221-E-006-147-MY3. We further offer our special thanks to the reviewers for their valuable comments and suggestions, which materially improved the quality of this paper.

## References

- 1. J. Dean and S. Ghemawat: MapReduce: Simplified Data Processing on Large Clusters, presented at the OSDI’04: Sixth Symposium on Operating System Design and Implementation, San Francisco, CA, Dec. 2004.
- 2. J. Dean and S. Ghemawat: MapReduce: Simplified data processing on large clusters. Communications of the ACM, vol. 51, no. 1, pp. 107–113, 2008.
- 3. Communications of the ACM, vol. 53, no. 1, pp. 72–77, Jan. 2010.
- 4. M. Zaharia, A. Konwinski, A. D. Joseph, R. Katz, and I. Stoica: Improving MapReduce Performance in Heterogeneous Environments. In OSDI’08: Proceedings of the 8th USENIX Conference on Operating Systems Design and Implementation, Berkeley, CA, USA, 2008, pp. 29–42.
- 5. Q. Chen, D. Zang, M. Guo, Q. Deng, and S. Guo: SAMR: A Self-adaptive MapReduce Scheduling Algorithm in Heterogeneous Environment, presented at the CIT’10: IEEE 10th International Conference on Computer and Information Technology, 2010, pp. 2736–2743.
- 6. H.-H. You, C.-C. Yang, and J.-L. Huang: A load-aware scheduler for MapReduce framework in heterogeneous cloud environments. In Proceedings of the 2011 ACM Symposium on Applied Computing, New York, NY, USA, 2011, pp. 127–132.
- 7. L. Lei, T. Wo, and C. Hu: CREST: Towards Fast Speculation of Straggler Tasks in MapReduce. In ICEBE’11 IEEE 8th International Conference on e-Business Engineering, 2011, pp. 311–316.
- 8. The Apache Software Foundation: Welcome to Apache Hadoop!. http://hadoop.apache.org/. Accessed 14-October-2014
- 9. The Apache Software Foundation: Powered By Hadoop Wiki. http://wiki.apache.org/hadoop/PoweredBy. Accessed 14-October-2014
- 10. Wikipedia: Apache Hadoop — Wikipedia, The Free Encyclopedia. http://en.wikipedia.org/w/index.php?title=Apache_Hadoop&oldid=629397762. Accessed 14-October-2014
- 11. Wikipedia: MapReduce — Wikipedia, The Free Encyclopedia. http://en.wikipedia.org/w/index.php?title=MapReduce&oldid=629287901. Accessed 14-October-2014
