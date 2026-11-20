```
GO
EXEC sys.sp_configure 'min server memory', 1024;
GO
EXEC sys.sp_configure 'max server memory', 4096;
GO
RECONFIGURE;
GO
```

If you have deployed more than one instance of the Database Engine on a single host server, you can manage memory by using the following strategies:

+   - Use maximum server memory to limit the amount of memory each instance uses. Allocate memory based on expected instance usage. Ensure that the total allocated memory does not exceed the total physical memory of the host system. This strategy has the drawback of limiting an instance to an upper boundary when other instances might not fully use their allocation.

+   - Use minimum server memory to establish minimum memory settings for each instance. Ensure that the total minimum memory sum is 1 or 2 GB less than the total physical memory of the host system. This strategy has the advantage of allowing instances to use more than a fixed allocation when possible.

+   - If you do nothing, the host operating system allocates memory on a first-come, first-served basis. SQL Server 2012 does not attempt to balance memory usage across instances, meaning that memory might be disproportionately allocated when in contention. To avoid this, Microsoft recommends that you use either the maximum server memory or minimum server memory allocation strategy on computers that host multiple SQL Server 2012 instances.

# MORE INFO MEMORY ALLOCATION

You can learn more about memory allocation at http://msdn.microsoft.com/en-us/library/ms178067(v=SQL.110).aspx.

# Configuring Processor and I/O Affinity

Processor affinity assigns specific server processors to specific threads. This eliminates processor reloads and reduces thread migration across processors. I/O affinity binds an instance's disk I/O to a specific set of CPUs. You configure processor and I/O affinity on the Processors page of a instance's Server Properties dialog box, as shown in Figure 2-3. The default setting for each instance is to configure processor affinity mask and I/O affinity mask automatically for all processors on the host server.