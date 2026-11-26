# Example

You can use the MSGLEVEL= option to determine whether SAS is using an index. The following SAS log messages show examples of the INFO messages that indicate whether an index was used.

**Table 13.2 SAS Log**

6 options msglevel=i;
7
8 proc print data=sasuser.revenue;
9 where flightid ne 'IA11200';
INFO: Index FlightID not used. Increasing bufno to 3 may help.

**Table 13.3 SAS Log**

11 options msglevel=i;
12
13 data somflights;
14 set sasuser.revenue;
15 where flightid > 'IA11200';
INFO: Index FlightID selected for WHERE clause optimization.

# Managing Indexes with PROC DATASETS

# Overview

You have seen how to create an index at the same time that you create a data set. You can also create an index on an existing data set, or delete an index from a data set. One way to accomplish either of these tasks is to rebuild the data set. However, rebuilding the data set is not the most efficient method for managing indexes.

You can use the DATASETS procedure to manage indexes on an existing data set. This uses fewer resources than it would to rebuild the data set. You use the MODIFY statement with the INDEX CREATE statement to create indexes on a data set. You use the MODIFY statement with the INDEX DELETE statement to delete indexes from a data set. You can also use the INDEX CREATE statement and the INDEX DELETE statement in the same step.