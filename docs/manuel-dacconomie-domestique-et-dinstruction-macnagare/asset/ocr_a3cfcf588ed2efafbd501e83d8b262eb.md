# Lesson Summary

+   - A Windows Server Failover Cluster must be created prior to installing a failover cluster instance.

+   - Windows Server 2008 Enterprise and Datacenter editions and Windows Server 2008 R2 Enterprise and Datacenter editions can function as host operating systems for failover cluster instances.

+   - To install a failover cluster instance, first run advanced cluster preparation on all nodes and then run advanced cluster completion on the node that has control of the shared storage device.

+   - Multi-subnet failover clusters have nodes on separate TCP/IP subnets.

+   - Use the Failover Cluster Manager console or the Move-ClusterGroup PowerShell cmdlet to perform manual failover.

+   - In the event of hardware failure, evict the failed node from the cluster and then join it after it is repaired before reinstalling SQL Server.

# Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

+   1. Which of the following operating systems can you use as the host operating system for a SQL Server 2012 multi-subnet failover cluster instance?
+   A. Windows 7 Enterprise edition
+   B. Windows Server 2008 Enterprise edition
+   C. Windows Server 2008 R2 Enterprise edition
+   D. Windows Vista Ultimate edition

+   2. Which of the following Windows PowerShell commands can you use to perform failover of a SQL Server failover cluster instance from one node to another?
+   A. Move-ClusterGroup
+   B. Move-ClusterResource
+   C. Move-ClusteredSharedVolume
+   D. Move-ClusterVirtualMachineRole

+   3. The primary node of a four-node SQL Server failover cluster instance fails due to a hardware failure. Replacement hardware will not arrive for 48 hours. Which of the following steps should you take first to remedy this situation?
+   A. Evict the failed node.
+   B. Evict the new primary node.