![](bbox=[0.19, 0.05, 0.63, 0.33])

FIGURE 2-15 New Resource Governor workgroup

You can create a workload governor by using the CREATE WORKLOAD GROUP Transact-SQL statement and then running the ALTER RESOURCE GOVERNOR RECONFIGURE statement. For example, use the following to create a groupBeta workload group name associated with the poolAlpha pool:

```
CREATE WORKLOAD GROUP groupBeta
USING pool1Alpha;
GO
ALTER RESOURCE GOVERNOR RECONFIGURE;
GO
```

**MORE INFO WORKLOAD GROUPS**
You can learn more about workload groups at http://msdn.microsoft.com/en-us/library/hh510228(v=SQL.110).aspx.

**EXAM TIP**
Remember the difference between resource pools and workload groups.

# Resource Governor Classification

Resource Governor classification allocates incoming sessions to a workload group based on session properties. You can create classifier functions as a way of customizing the classification logic. For example, you might create two resource pools, Night and Day. You create similarly named workload groups associated with these resource pools. After these resource pools and workload groups are created, you create a table by which to define the times to be used so