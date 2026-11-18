# IDP: An Innovative Data Placement Algorithm for Hadoop Systems*

Chia-Wei Lee¹, Horng-Chyau Huang¹, and Sun-Yuan Hsieh¹,²,³**

¹Institute of Medical Informatics,
²Department of Computer Science and Information Engineering,
³Institute of Manufacturing Information and Systems,
National Cheng Kung University,
No.1, University Road, Tainan 701, TAIWAN

**Abstract.** In this paper, we propose a data placement strategy to deal with the imbalanced workload problem on DataNodes. Basing on computing capability of each node in a heterogeneous Hadoop cluster, the proposed strategy can balance the data that was stored in the DataNode such that the cost of data transfer time can be tremendously reduced. As a result, the Hadoop overall performance can be greatly improved. Experimental results demonstrate that the proposed data placement strategy can highly decrease the execution time and thus improves Hadoop performance in a heterogeneous cluster.

**Keywords:** Data Placement, Hadoop, Heterogeneous, MapReduce.

# 1 Introduction

In the Hadoop architecture, data locality is one of the most important factors that will have tremendous impact on Hadoop performance. However, in a heterogeneous environment, the data required by a task is often non-local, which degrade the performance of Hadoop. In Hadoop default environment, each node has same ability of execution and hard disk storage capacity in a homogeneous environment cluster. When data is written into the Hadoop Distributed File System (short HDFS), the data will be partitioned to a great amount of blocks within equivalent size that is adjusted by the programmer; then, Hadoop would balance data load by distributing the blocks to each node averagely. Such a data placement strategy can achieve load balance, which is very efficient and practical in a homogeneous cluster. Because in a homogeneous environment, each node is assigned with equivalent workload, which implies that it is unnecessary to move a large amount of data from one node to another node. However, in a heterogeneous environment, the nodes of the execution time and hard disk capacity