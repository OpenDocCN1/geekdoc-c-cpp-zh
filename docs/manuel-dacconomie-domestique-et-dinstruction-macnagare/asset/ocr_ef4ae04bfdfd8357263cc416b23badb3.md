# Lesson 1: Working with Performance Monitor

Performance Monitor, often referred to as PerfMon, is a Microsoft Windows utility that captures statistical information about the hardware environment, operating system, and any applications that expose properties and counters. It can collect and display real-time performance data in the form of counters for server resources such as processor and memory use and for many SQL Server–specific resources such as locks and transactions.

In this lesson, you learn how to use Performance Monitor to gather counters into counter logs, which can be used to troubleshoot system and performance issues.

> **After this lesson, you will be able to:**
> 
> - Use Performance Monitor.
> - Select performance counters.
> 
> **Estimated lesson time:** 30 minutes

# Getting Started with Performance Monitor

Performance Monitor can be used to collect and view system metrics so administrators can gather information to aid in diagnosing performance issues. It provides real-time monitoring of health and performance counters. Performance Monitor also provides the ability to capture data from different data collectors either on demand or on a scheduled basis.

Windows Server 2008 introduced the concept of data collector sets for Performance Monitor. A data collector set provides the ability to group data collectors into reusable elements for different performance-monitoring scenarios.

The following is the basic terminology for Windows Performance Monitor:

+   - An object is a resource that can be monitored.
+   - An object exposes one or more counters.
+   - A counter might have several instances if more than one resource of that type exists.

For example, an object called Processor consists of a number of counters. The Processor object provides metrics related to the processors that are available for the server. One of the most commonly used counters for the Processor object is the % Processor Time counter, which offers a set of instances that represent the individual processor cores that exist on the system. In addition, the _Total value represents all the instances combined.

Many applications expose application-related statistical data to Performance Monitor. SQL Server exposes a large number of objects and counters. The SQL Server objects have the naming convention shown in Table 9-1.