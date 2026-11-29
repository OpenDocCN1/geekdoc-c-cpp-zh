![](bbox=[0.136, 0.053, 0.672, 0.335])

FIGURE 9-5 Saving a trace to a table

After you check Save To File, you enter the following information:

+   A Trace Name, which is the filename for the trace, is required. The default file type for a trace file is .trc.

+   Select the Save To File check box and then set the file size of the trace file. The default is 5 MB. The file size should be based on the amount of activity that is being captured. When the Enable File Rollover check box is selected and the maximum file size is reached, SQL Server Profiler creates a new trace file and incrementally increases the file number.

> **NOTE EFFICIENCIES WITH TRACE DATA**
> 
> Creating trace files is an efficient way to quickly store trace data by using minimal system resources. You can store trace data into a trace table on another server, but this process is a heavy user of system resources.

+   The Server Processes Trace Data description for the trace properties means that the SQL Server service, rather than SQL Server Profiler, will write the output file. SQL Server Profiler can also capture trace data to a database table.

To avoid any additional performance overhead, it is recommended that trace data not be written directly to the SQL Server system that is being monitored.

# Trace Events

The information stored in a trace is divided into categories that contain events, each of which has attributes that are defined by columns on the Events Selection tab, as shown in Figure 9-6.