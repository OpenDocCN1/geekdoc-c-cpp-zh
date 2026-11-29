going below this value. If an instance never uses the minimum amount specified, that amount will not be reserved by the instance, and memory will be released back to the operating system.

> EXAM TIP
> Remember that the minimum reserve will not apply if the minimum reserved memory is not used.

When SQL Server 2012 is run on a 32-bit operating system, the lowest minimum memory value you can allocate is 64 MB. If SQL Server 2012 is run on a 64-bit operating system, the lowest minimum memory value you can allocate is 128 MB. The default setting for minimum server memory is 0, and the default maximum server memory is 2,147,483,647 MB. A setting of 0 means that the minimum maximum server memory value is not set. You can configure these values on the Memory page of an instance's properties, as shown in Figure 2-2.

![](bbox=[0.16, 0.35, 0.64, 0.69])

FIGURE 2-2 Server Properties Memory page

You can use sp_configure when advanced options are enabled to configure maximum and minimum server memory. For example, to configure an instance to use a minimum of 1024 MB of memory and a maximum of 8,096 MB of memory, use the following query:

```
EXEC sys.sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
```