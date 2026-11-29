For example, to install the Database Engine, Replication, Integration Services, and Connectivity features while designating the Kim Akers Contoso domain account for the MSSQLServer instance, use the following command:

```
Setup.exe /qs /Action=install1 /Features=SQLEngine,Replication,IS,Conn
/InstanceName=MSSQLServer /SQLSYSADMINACCOUNTS="Contoso\kim_akers"
/IAcceptSQLServerLicenseTerms
```

**MORE INFO INSTALLING ON SERVER CORE**
You can learn more about installing SQL Server 2012 on a computer running the Server Core version of Windows Server 2008 R2 at http://msdn.microsoft.com/en-us/library /hh231669(v=sql.110).aspx.

# Benchmarking a Server

Prior to deploying SQL Server 2012, you should determine the capacity of the I/O subsystem. SQLIO is a tool that you can use to determine this capacity. A benefit of SQLIO is that it allows you to identify hardware or I/O configuration issues before you deploy SQL Server 2012. SQLIO allows you to measure I/O against one or more test files to measure I/Os per second (IOPS), throughput (MB/s), and latency. SQLIO does this by reading and writing files of different sizes. You can increase the file size to simulate the projected size of your database. You determine the saturation point of an I/O subsystem by gradually increasing the load. The saturation point is the limit of your I/O subsystem's capacity.

**MORE INFO SQLIO INSTRUCTION VIDEO**
SQLIO is a complicated utility that requires complex configuration. You can learn more about SQLIO in the instructional video found at http://sqlserverpedia.com/blog/sql-server -performance-tuning/sqlio-tutorial/.

If you are running SQLIO on Windows 7 or Windows Server 2008 R2, you should create an exception for SQLIO in Data Execution Prevention (DEP). To do this, go to System Properties in Control Panel, click Advanced, Performance Options, and select the Data Execution Protection tab. Click Add and specify the path to SQLIO.EXE, as shown in Figure 1-8.

**MORE INFO TROUBLESHOOTING SQLIO**
To learn more about troubleshooting SQLIO, go to the TechNet article at http://social .technet.microsoft.com/wiki/contents/articles/1263.aspx.