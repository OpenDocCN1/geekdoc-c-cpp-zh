4. Verify that SQLCRG comes online on the other node.

> **EXAM TIP**
> You can move resources from one node to another node by using the Move-ClusterGroup PowerShell cmdlet when the FailoverClusters module is installed. For example, to move the SQLCRG resource from node SQL-C to node SQL-D, issue the following command:
> Move-ClusterGroup SQLCRG -SQL-D

# Troubleshooting Failover Clusters

If failover occurs because the primary node suffers irreparable hardware failure, you should perform the following steps:

+   1. Evict the failed node from the failover cluster instance. You can do this from the Failover Cluster Manager by right-clicking the failed node, choosing Move Actions, and then selecting Evict Node.
+   2. Verify that the failed node has been successfully evicted from the failover cluster.
+   3. Replace the hardware that has failed and then use the Failover Cluster Manager console to add the failed node back to the original cluster.
+   4. After the node has been added to the original cluster, run SQL Server setup to readmit the failed node to the failover cluster instance.

> **MORE INFO TROUBLESHOOTING FAILOVER CLUSTERS**
> You can learn more about troubleshooting failover clusters at http://msdn.microsoft.com/en-us/library/ms189117(SQL.110).aspx.

Quorum failure is a more complicated situation that is generally caused by persistent communications failure or by the problematic configuration of cluster nodes. Quorum failure must be resolved manually by performing the following steps:

+   1. Start the Windows Server Failover Cluster by using forced quorum on a single node. You do this by choosing Force Cluster Start from the Actions pane of the Failover Cluster Manager.
+   2. Start the Windows Server Failover Cluster service on additional nodes that can communicate with the node you started by using forced quorum.
+   3. Configure a new quorum mode and node vote configuration that reflect the realities of the quorum topology. For example, if two nodes are frequently unavailable due to persistent communication failure, reconfigure the quorum mode and vote assignments to remediate this problem.