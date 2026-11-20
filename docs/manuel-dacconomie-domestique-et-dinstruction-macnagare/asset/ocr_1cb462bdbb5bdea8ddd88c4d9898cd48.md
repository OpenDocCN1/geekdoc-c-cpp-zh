![](bbox=[0.166, 0.058, 0.642, 0.403])

FIGURE 2-19 Error logs stored

Members of the sysadmin fixed server role are able to trigger the error log to cycle by running the sp_cycle_errorlog stored procedure. For example, you can force the error log to cycle without restarting the Database Engine instance by running the following Transact-SQL code:

```
EXEC sp_cycle_errorlog;
GO
```

A similar stored procedure exists that enables you to cycle the SQL Server Agent error log file. You must run the sp_cycle_agent_errorlog stored procedure from the msdb database. You can accomplish this by using the following Transact-SQL code:

```
USE msdb;
GO
EXEC dbo.sp_cycle_agent_errorlog;
GO
```

**MORE INFO SP_CYCLE_ERRORLOG**
You can learn more about sp_cycle_errorlog at http://msdn.microsoft.com/en-us/library/ms188512(v=SQL.110).aspx.

# PRACTICE Deploy and Configure Additional SQL Server 2012 Instances

In this practice, apply what you learned about deploying an instance.