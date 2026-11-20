You can also use the Force option with the preceding PowerShell command if you do not want to be prompted, such as when using the command in a script.

**MORE INFO FAILOVER MODES**
You can learn more about failover modes at http://msdn.microsoft.com/en-us/library /hh213151.aspx.

# Configuring Readable Secondary Replicas

Readable secondary replicas can service read-only requests for database access, which enables you to offload read-only workloads from the primary replica. You can configure a secondary replica to be readable from the Availability Group Properties dialog box, as shown in Figure 8-19. There are three options when configuring a readable secondary: No, Yes, and Read-intent only. The difference between Yes and Read-intent is that when you configure Read-intent, only read-only connections are allowed to the secondary databases on the secondary replica. When you configure Yes, all connections are allowed to secondary databases on the secondary replica but only for read access.

![](bbox=[0.163, 0.422, 0.643, 0.772])

FIGURE 8-19 Readable secondary replicas

You can configure readable secondary properties for a replica by using the ALTER AVAILABILITY GROUP Transact-SQL statement with the SECONDARY_ROLE option.