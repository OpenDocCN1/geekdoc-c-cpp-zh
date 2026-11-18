

node. 为了实现异构环境的效果，每个节点的容量各不相同。我们在每个节点上设置了不同数量的CPU和内存。总共，我们在三个环境中进行实验。第一个环境包含1个CPU和8个CPU，第二个包含1个CPU和4个CPU，第三个包含1个CPU、4个CPU和8个CPU，虚拟机数量分别为12、18和9。为简化起见，我们设置1个CPU的虚拟机具有1 GB内存和1 GB磁盘，以此类推，4个CPU的机器具有4 GB内存和4 GB磁盘。所有使用的虚拟机操作系统均为Ubuntu 12.04 LTS。使用的Hadoop版本为Hadoop-0.20.205.0。

### 3.2 Workload

### 3.2 工作负载

Our experimental workload consists of a set of representative benchmark that run concurrently. We can run the same benchmark with different input data set of varying sizes. The benchmarks used in our experiments are as follows:

我们的实验工作负载由一组并发运行的代表性基准组成。我们可以使用不同大小的输入数据集运行相同的基准。我们实验中使用的基准如下：

- 1. Wordcount: This application computes the occurrence frequency of each word in the Wikipedia article history dataset.
- 1. Wordcount：该应用程序计算维基百科文章历史数据集中每个单词的出现频率。

- 2. Terasort: This application sorts a set of records that is randomly generated. The application uses identity map and identity reduce functions as the MapReduce framework does the sorting.
- 2. Terasort：该应用程序对一组随机生成的记录进行排序。该应用程序使用标识映射和标识归约函数，就像MapReduce框架执行排序一样。

- 3. Grep: A map/reduce program that counts the matches of a regex in the input.
- 3. Grep：一个map/reduce程序，用于计算输入中正则表达式的匹配次数。

- 4. Pi: Counting the ratio of a circle's circumference to its diameter.
- 4. Pi：计算圆周长与直径之比。

By using these four benchmarks, we test our policy by requesting 50 jobs, which was composed of the four benchmarks mentioned above, total job size was 20 GB. Furthermore, the request information for testbed workload is listed in Table 1. Aiming to the accuracy of the experiment, we stagger multiple different jobs in the request.

使用这四个基准，我们通过请求50个作业来测试我们的策略，这些作业由上述四个基准组成，总作业大小为20 GB。此外，测试平台工作负载的请求信息列在表1中。为了实验的准确性，我们在请求中错开多个不同的作业。

# Table 1. The job information for testbed workloads.

# 表1. 测试平台工作负载的作业信息。

| Job | Benchmark | Data Size(GB) | Block Size(MB) |
|---|---|---|---|
| 作业 | 基准 | 数据大小(GB) | 块大小(MB) |
| Job1 | Terasort | 2 | 128 |
| Job2 | Wordcount | 1 | 128 |
| Job3 | Pi | 1 | 128 |
| ... | ... | ... | 128 |
| Job50 | Grep | 1 | 128 |

### 3.3 Scalability

### 3.3 可扩展性

Being able to leverage more nodes to process large amounts of data is an essential feature of Hadoop. We want to ensure that IDP can deliver scalability in a similar manner. Hence, we measure the total execution time of request in two scaling patterns: one with fixed amount of input data (20 GB) and increasing number

能够利用更多节点来处理大量数据是Hadoop的基本特性。我们希望确保IDP能以类似的方式提供可扩展性。因此，我们以两种扩展模式测量请求的总执行时间：一种是固定输入数据量（20 GB）并增加节点数量，

![](img/207b1156b3e1975e9436d1783250becc_86_0.png)

(a) IDP without phase2

(a) 无阶段2的IDP

![](img/207b1156b3e1975e9436d1783250becc_86_1.png)

(b) IDP

(b) IDP

![](img/207b1156b3e1975e9436d1783250becc_86_2.png)

(c) DDP

(c) DDP

Fig. 1. The scalability of fixed number of nodes.

图1. 固定节点数量的可扩展性。

of nodes, and the other with fixed number of nodes and increasing amount of data. Meanwhile, we also compare the results of IDP without Phase 2 as well as DDP[1].

节点数量，另一种是固定节点数量并增加数据量。同时，我们还将无阶段2的IDP以及DDP[1]的结果进行比较。

Figure 1 shows the scalability with fixed number of nodes. All the environments can achieve linear scalability. We could notice that when data size increases, the performance difference between the environments can be easily observed. We can also see that in Figure 1(a) and 1(b), as data size gets higher, the execution time of environment 1 can be faster than others, meanwhile the performance of environment 3 can be very similar to environment 1. The reason is that when we have three different numbers of cores in our cluster, the second one will not have significant influence on the performance; in other words, only the best and the worst machines play a decisive role in the whole cluster. In addition, the difference between Figure 1(a) and 1(b) is having phase2 or not. Compared to Figure 1(a), while the IDP implements phase2, the good performance can be easily seen in Figure 1(b). Also, we could notice an interesting phenomenon in Figure 1(c), when data size gets bigger and bigger, the range of execution time is wider than for small data sizes. We speculate that when data size gets bigger, the probability of job failure will get higher as well. However, the replication of data block has been set to one. In this case, when a job or DataNode fails, the NameNode will re-schedule the failed job to process the certain data block again. NameNode does not have other replicas to be re-executed by tasks. Under this circumstance, the mechanism of trying again will be executed until the job finishes its work or the NameNode kills this job. Figure 2 shows the scalability with a fixed size of input data. Again both environments 1, 2 and 3 can achieve good scalability. As the number of nodes increase, the execution time

图1显示了固定节点数量的可扩展性。所有环境都可以实现线性可扩展性。我们可以注意到，当数据量增加时，环境之间的性能差异可以轻易观察到。我们还可以看到，在图1(a)和1(b)中，随着数据量增大，环境1的执行时间可能比其他环境更快，同时环境3的性能可能与环境1非常相似。原因是，当我们的集群中有三种不同数量的内核时，第二种不会对性能产生显著影响；换句话说，只有最好的和最差的机器在整个集群中起决定性作用。此外，图1(a)和1(b)之间的区别在于是否有阶段2。与图1(a)相比，当IDP实现阶段2时，图1(b)中可以轻易看到良好的性能。另外，我们可以在图1(c)中注意到一个有趣的现象，当数据量越来越大时，执行时间的范围比小数据量时更宽。我们推测，当数据量增大时，作业失败的概率也会随之增加。然而，数据块的副本数已设置为1。在这种情况下，当作业或DataNode失败时，NameNode会重新调度失败的作业来再次处理某个数据块。NameNode没有其他副本可供任务重新执行。在这种情况下，重试机制将一直执行，直到作业完成其工作或NameNode终止该作业。图2显示了固定输入数据大小的可扩展性。同样，环境1、2和3都可以实现良好的可扩展性。随着节点数量的增加，执行时间

![](img/207b1156b3e1975e9436d1783250becc_87_0.png)

Fig. 2. The scalability of fixed amount of input data.

图2. 固定输入数据量的可扩展性。

decreased exponentially. In addition, we could notice that the execution time of DDP is similar to IDP; as a result, we speculate that the size of data is the critical factor to influence the performance of DDP and IDP. In other words, basically, the performance of IDP and DDP is similar. However, DDP might encounter job failure in large jobs, and the reason was analyzed before. Last but not least, it is worth mentioning that we did not test environment 3 within 10 nodes, since we do not have enough nodes (we only have 9 nodes at most in environment 3). The results in this section adequately demonstrate that IDP is able to efficiently accelerate job execution, and achieve comparable scalability as Hadoop for large-scale data processing.

呈指数级下降。此外，我们可以注意到DDP的执行时间与IDP相似；因此，我们推测数据量是影响DDP和IDP性能的关键因素。换句话说，基本上，IDP和DDP的性能相似。然而，DDP在大型作业中可能会遇到作业失败，其原因之前已分析过。最后但同样重要的是，值得注意的是，我们没有在10个节点内测试环境3，因为我们没有足够的节点（环境3中最多只有9个节点）。本节的结果充分证明，IDP能够高效加速作业执行，并为大规模数据处理实现与Hadoop可比拟的可扩展性。

### 3.4 Locality

### 3.4 数据本地性

![](img/207b1156b3e1975e9436d1783250becc_87_1.png)

Fig. 3. Locality of Hadoop, DDP, IDP without phase2 and IDP.

图3. Hadoop、DDP、无阶段2的IDP和IDP的数据本地性。

As shown in Figure 3, IDP brings the data locality to nearly 99-100% for all experiment environments, whereas Hadoop default schedulers have lower data locality. The reason is that, in phase 2 we put the first data block on the slowest DataNode such that there are at least two data blocks on the slowest rack. In other words, we enhance the probability of letting data, which is going to be processed by task, to be local. The difference between doing phase2 and without phase2 is also shown in Figure 3, we can clearly see that without doing phase2, the locality will perform lower. We can also learn from Figure 3 that IDP without phase2 is useless. To sum up, Hadoop default policy and IDP without phase2 will have higher probability to move data blocks from the fast DataNode to a slower one, or from the fast rack to a slower rack. It is undeniable that phase 2 plays an imperative role in our algorithm.

如图3所示，IDP将所有实验环境的数据本地性提高到近99-100%，而Hadoop默认调度器的数据本地性较低。原因是，在阶段2中，我们将第一个数据块放在最慢的DataNode上，这样最慢的机架上至少有两个数据块。换句话说，我们增强了让即将由任务处理的数据本地化的概率。图3还显示了执行阶段2与不执行阶段2之间的差异，我们可以清楚地看到，不执行阶段2时，本地性会更低。我们还可以从图3中了解到，无阶段2的IDP是无用的。总而言之，Hadoop默认策略和无阶段2的IDP更有可能将数据块从快速DataNode移动到较慢的DataNode，或从快速机架移动到较慢的机架。不可否认的是，阶段2在我们的算法中起着至关重要的作用。

### 3.5 Overall performance of IDP

### 3.5 IDP的整体性能

![](img/207b1156b3e1975e9436d1783250becc_88_0.png)

![](img/207b1156b3e1975e9436d1783250becc_88_1.png)

![](img/207b1156b3e1975e9436d1783250becc_88_2.png)

Fig. 4. The Performance of environment 1, 2 and 3.

图4. 环境1、2和3的性能。

We run Hadoop default data placement policy, DDP, IDP without phase2 and IDP with different data sizes and different numbers of slave nodes. We choose the block size per split as 128 MB. Each slave has two Map Task slots and one Reduce Task slots. Figure 4 shows the performance of environment 1, 2 and 3 in IDP respectively. The Y-axis shows the execution time of completion for map and reduce tasks. The X-axis shows the number of slaves. As shown in Figure 4. IDP speeds up the total execution time significantly for three environments. Although the execution time of the slowest DataNode in IDP is slower than some DataNodes in Hadoop environment, they are still faster than the others in Hadoop.

我们运行Hadoop默认数据放置策略、DDP、无阶段2的IDP和IDP，使用不同的数据大小和不同数量的从节点。我们将每个分割的块大小选择为128 MB。每个从节点有两个Map任务插槽和一个Reduce任务插槽。图4分别显示了IDP中环境1、2和3的性能。Y轴显示map和reduce任务的完成执行时间。X轴显示从节点的数量。如图4所示，IDP显著加速了三个环境的总执行时间。虽然IDP中最慢DataNode的执行时间比Hadoop环境中的一些DataNode慢，但它们仍然比Hadoop中的其他节点快。

![](img/207b1156b3e1975e9436d1783250becc_89_0.png)

Fig. 5. Overall performance comparison.

图5. 整体性能比较。

Figure 5 shows the average performance of our experiment environment, which was designed to test our algorithm. The Y-axis shows the execution time of completion for map and reduce tasks. We can clearly see that the proposed strategy improves the overall Hadoop performance at least 14.9%. Moreover, when the difference of computing capability between each DataNode gets much greater, the performance difference will get much more obvious. Meanwhile, results once again give us that the performance of IDP is analogous to DDP as well as IDP without phase2 is useless.

图5显示了我们实验环境的平均性能，该环境旨在测试我们的算法。Y轴显示map和reduce任务的完成执行时间。我们可以清楚地看到，所提出的策略将整体Hadoop性能提高了至少14.9%。此外，当每个DataNode之间的计算能力差异变得更大时，性能差异会变得更加明显。同时，结果再次表明，IDP的性能与DDP类似，而无阶段2的IDP是无用的。

## 4 Conclusion

## 4 结论

In this paper, we propose a data placement strategy, called Innovative Data Placement policy (IDP), which focuses on allocation of data blocks, in order to enhance overall Hadoop performance. In the future, we will focus on how to place related data blocks nearby, anticipating that this can enhance Hadoop performance more than ever.

在本文中，我们提出了一种名为创新数据放置策略（Innovative Data Placement policy，IDP）的数据放置策略，专注于数据块的分配，以增强整体Hadoop性能。未来，我们将专注于如何将相关数据块放置在附近，预期这可以比以往更大程度地提升Hadoop性能。

## References

## 参考文献

- 1. Chia-Wei Lee, Kuang-Yu Hsieh, Sum-Yuan Hsieh, and Hung-Chang Hsiao: A Dynamic Data Placement Policy for Hadoop in Heterogeneous Environments Big Data Research 1, 14–22 (2014)
- 1. Chia-Wei Lee, Kuang-Yu Hsieh, Sum-Yuan Hsieh, and Hung-Chang Hsiao：异构环境中Hadoop的动态数据放置策略。Big Data Research 1, 14–22 (2014)

- 2. B. He, W. Fang, Q. Luo, N. Govindaraju, and T. Wang: Mars: A MapReduce Framework on Graphics Processors. In: Proceedings of the 17th international conference on Parallel architectures and compilation techniques(PACT), pp 260–269 (2008)
- 2. B. He, W. Fang, Q. Luo, N. Govindaraju, and T. Wang：Mars：图形处理器上的MapReduce框架。载于：第17届国际并行架构与编译技术会议(PACT)论文集，第260–269页 (2008)

- 3. M. Isard, M. Budiu, Y. Yu, A. Birrell, and D. Fetterly: Dryad: distributed data-parallel programs from sequential building blocks. In: Proceedings of the 2nd ACM European Conference on Computer Systems, pp 59–72 (2007)
- 3. M. Isard, M. Budiu, Y. Yu, A. Birrell, and D. Fetterly：Dryad：从顺序构建块构建的分布式数据并行程序。载于：第2届ACM欧洲计算机系统会议论文集，第59–72页 (2007)

