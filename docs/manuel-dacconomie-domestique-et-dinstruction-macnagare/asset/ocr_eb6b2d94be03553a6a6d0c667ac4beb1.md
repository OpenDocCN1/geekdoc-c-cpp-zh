+   - Your configuration supports non-SQL Server nodes participating in the replication.
+   - Applications do not require tables to be transactionally consistent.

Merge replication uses the SQL Server Snapshot Agent and the Merge Agent. If the Merge Agent detects a conflict, such as the same row being updated with different values at different locations, the conflict resolver determines which data is accepted. Peer-to-peer replication does not use a conflict agent or provide conflict resolution.

When you are configuring a subscription in merge replication, you specify a subscription type and a conflict resolution priority, as shown in Figure 7-20. A server subscription enables you to set a conflict resolution priority, which is a figure between 0 and 99.99, with servers assigned a higher priority overriding servers assigned a lower priority. When you configure the Client subscription type, the priority for conflict resolution is “first to publisher wins.” The default type is Server, and the default priority is 75. You can view conflicts by right-clicking the merge publication and selecting View Conflicts. You can view conflicts only if conflicts have occurred. When a conflict occurs between a publisher and subscriber, the publisher change is kept, and the subscriber change is dropped.

![](bbox=[0.17, 0.38, 0.61, 0.71])

# FIGURE 7-20 Conflict resolution priority

> # MORE INFO ADVANCED MERGE REPLICATION CONFLICT MANAGEMENT
> 
> You can learn about advanced merge replication conflict resolution technologies, including COM-base custom resolvers, at http://msdn.microsoft.com/en-us/library/ms151257(SQL.110).aspx.