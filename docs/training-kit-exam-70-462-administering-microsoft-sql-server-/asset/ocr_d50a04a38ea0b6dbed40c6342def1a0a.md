# Lesson 4: Using the Data Collector Tool

Dynamic management views (DMVs) and dynamic management functions (DMFs) expose information about the state of the system. The values that these dynamic management objects return are not persisted when the instance is restarted because the values reside in memory only while the server is running. One of the disadvantages of using dynamic management objects is that the majority of objects return real-time data, and those objects that return historical data return the data as an aggregation. To diagnose performance issues effectively, you must see high-level aggregated trends over time and see the detailed information to identify issues. The SQL Server data collector is designed to resolve this gap.

After this lesson, you will be able to:

+   - Capture and manage performance data.
+   - Analyze collected performance data.

Estimated lesson time: 30 minutes

# Capturing and Managing Performance Data

To perform effective performance tuning and monitoring, you must be able to capture historical data and access detailed data when investigating issues. The data collector was introduced in SQL Server 2008 as a mechanism to collect this performance-based data. It contains a number of components, including a central warehouse for storing performance data, jobs for collecting and loading data to the warehouse, and a number of reports for analyzing the performance information.

# Using the Data Collector

![](bbox=[0.08, 0.62, 0.13, 0.65])

The data collector is a core component of the data collection platform for SQL Server 2012 and the tools that are provided in SQL Server. The data collector provides one central point for data collection across your database servers and applications. This collection point can obtain data from a variety of sources and is not limited to performance data, unlike SQL Trace (which was covered in the “Understanding SQL Trace” section in Lesson 2).

![](bbox=[0.08, 0.73, 0.13, 0.76])

The data collector stores the collected data in a relational database known as the management data warehouse (MDW). Data collection runs either constantly or on a user-defined schedule. You can adjust the scope of data collection to suit your test or production environments. For example, the data warehouse enables you to manage the data that you collect by setting different retention periods for your data. The data collector supports dynamic tuning for data collection and is extensible through its API.