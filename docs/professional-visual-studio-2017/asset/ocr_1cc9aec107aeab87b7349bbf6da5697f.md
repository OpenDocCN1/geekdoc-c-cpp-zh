![](bbox=[0.335, 0.085, 0.655, 0.365])

# FIGURE 28-5

The HQL file is where the work is done. For the most part, the Hive project is really a container for scripts that you wish to run against a particular HDInsight cluster. Add the following script to the Script.Hql file:

```
set hive.execution.engine=tez;
DROP TABLE log4jLogs;
CREATE EXTERNAL TABLE log4jLogs (t1 string, t2 string, t3
string,
t4 string, t5 string, t6 string, t7 string)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ' '
STORED AS TEXTFILE LOCATION '/example/data/';
SELECT t4 AS sev, COUNT(*) AS count FROM log4jLogs
WHERE t4 = '[ERROR]' AND
INPUT__FILE__NAME LIKE '%.log'
GROUP BY t4;
```

This script will be used to demonstrate the basic execution of a Hive query and to see the different output that is available. The functionality of the query is relatively simple. First, it drops a table called log4jLogs. Next it creates an external table of the same name. This table is defined with a number of string columns where each column is delimited by a space. The source for this table is text files found in /example/data/. This directory is included with the generic HDInsight cluster, and it contains a file called sample.log which is