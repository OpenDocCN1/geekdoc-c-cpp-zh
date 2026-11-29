SQL Server Profiler can filter events; filters limit the events collected in a trace. If a filter is not set, all events of the selected event classes are returned in the trace output. It is not mandatory to set a filter for a trace; however, a filter minimizes the overhead that is incurred during tracing.

SQL Server Profiler supports the use of templates, which are predefined sets of events, and the use of event data columns to simplify the creation of a SQL Profiler trace. Standard templates are provided with the tool, and the user can create and reuse custom templates. You can use captured traces when tuning the performance of an application or when specific performance issues are occurring. If you are using a trace to diagnose an issue, you can use it in conjunction with data from the Windows Performance Monitor to correlate the relationship between system resources and the execution of queries.

SQL Server Profiler is a graphical tool, and it is important to realize that it can have significant performance impact on the server being traced. SQL Trace is a library of system stored procedures that can minimize this impact. The SQL Trace stored procedures are described in more detail in the “Understanding SQL Trace” section later in this chapter.

Extended Events also provides capabilities for tracing SQL Server activity. Extended Events was first made available in SQL Server 2008, and in SQL Server 2012 the number of light-weight events has been increased. All the events and fields available in SQL Profiler are now available in Extended Events and in a graphical user interface (shown in Figure 9-4), covering more use cases and enabling new debugging opportunities. You learn more about Extended Events in the “Capturing Activity with Extended Events Profiler” section later in this chapter.

![](bbox=[0.16, 0.49, 0.7, 0.65])

FIGURE 9-4 SQL Server Profiler graphical user interface

# Tracing Output Options

When a SQL Server Profiler trace is running, the captured events are loaded into a graphical grid within the SQL Server Profiler user interface, and the profiler can store the captured event details to either a file or a table in a SQL Server database. Capturing a SQL Server Profiler trace to a file is the most efficient output option. When configuring the file output, use Trace Properties, as shown in Figure 9-5.