![](bbox=[0.175, 0.085, 0.805, 0.375])

Fig.3. The conception architecture of cloud computing platform

platform across the three sites. Within the distributed data storage environment, we have designed several failure groups and quorum nodes to avoid the single point of failure (SPOF) issue as well as to increase its overall service performance. Additionally, with the real-time data replication function, a minimum of two copies of the data are stored at the three sites at any given time. The file system also periodically creates snapshots of the data to prevent it from being deleted abnormally or by natural disasters (e.g. earthquake, flood, etc.). These protection measures are adopted for the purpose of increasing the reliability and integrity of the stored data.

# 2.2 Computing Resource

The computing resource was composed of two sets of computing platforms to explore a variety of process execution flows. One is a VM group composed of 9 nodes of virtual machines and the other is a multi-core supercomputer, nicknamed Windrider. Windrider consists of 8 compute clusters and one large memory cluster, in total over 25,600 CPU cores, 73,728 GB memory, and 1,074 TB disk. The system, offers an aggregate performance over 177 TFLOPS, is the most powerful computing facility in Taiwan at the moment. The VM platform is made up of 9 computing nodes – a 4+1 VM cluster, a master workflow control, and 3 other computing nodes.

Given VM group and supercomputer have different resource schedulers, an interface to bridge the two schedulers is required so users can compose and submit jobs based on computation requirements without knowing the details of the schedulers. A middleware, Job Dispatcher, was developed to direct the workflow agent to submit jobs to the proper platform and tracks status.