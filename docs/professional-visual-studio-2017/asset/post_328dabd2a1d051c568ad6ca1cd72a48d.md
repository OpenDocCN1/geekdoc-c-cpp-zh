
![](img/4b094f2fedf2a850ca45ab75a3c83389_854_0.png)

### FIGURE 28-1

Underneath your Azure node in Server Explorer, you will see an HDInsight node. Expanding this node displays all of the HDInsight deployments in your subscription. Each of those deployments can be further expanded to show the database, storage, and log files associated with the cluster.

The management capabilities through Server Explorer are relatively limited. For example, you can’t create an HDInsight cluster through Server Explorer, although you can connect to an existing one if you know the connection URL, storage name, key, and administrator credentials for the cluster. This process is launched by right-clicking on the HDInsight node and choosing the Add a HDInsight Cluster option from the context menu.

If you right-click on an existing cluster, you have a number of choices. From a management perspective, you can choose to manage your cluster through the Azure Portal by selecting the Manage Cluster in Azure Portal option. You can run a Hive query or view the jobs that are currently running in the cluster.

For an individual Hive database, you have the option to be able to create a table through Server Explorer. Right-click on the database and select the Create a table menu option. The script designer shown in Figure 28-2 appears.

![](img/4b094f2fedf2a850ca45ab75a3c83389_855_0.png)

### FIGURE 28-2

This designer is used to create HQL (Hive Query Language) statements that create tables within Hive. As you can see from the lower portion of the screen, the syntax for HQL is similar to T-SQL. The top portion of the screen gives you a visual reference for some of the options, but if you have the skill set, you can always write the HQL directly. At the top, you can define the columns and data types that appear in the table, give the table a name, and indicate whether the table will be external (stored as a file in the file system) or just kept in the database. Under the advanced settings, you can choose the file format (the choice is a text file), and specify the field (or column), collection (or row), and map key delimiters. When you create a new table, it appears in the list of tables for the database. If you right-click on any of those tables, you can view the first 100 rows of the table in a grid, as seen in Figure 28-3.

| hivesampletable.clientid | hivesampletable.querytime | hivesampletable.market | hivesampletable.deviceplatform | hivesampletable.devicemake | hivesampletable.devicemodel | hivesampletable.state |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 8 | 18:54:20 | en-US | Android | Samsung | SCH-i500 | California |
| 23 | 19:19:44 | en-US | Android | HTC | Incredible | Pennsylvania |
| 23 | 19:19:47 | en-US | Android | HTC | Incredible | Pennsylvania |
| 28 | 01:37:50 | en-US | Android | Motorola | Droid X | Colorado |
| 28 | 00:53:31 | en-US | Android | Motorola | Droid X | Colorado |
| 28 | 00:53:50 | en-US | Android | Motorola | Droid X | Colorado |
| 28 | 16:44:21 | en-US | Android | Motorola | Droid X | Utah |
| 28 | 16:44:41 | en-US | Android | Motorola | Droid X | Utah |
| 28 | 01:37:19 | en-US | Android | Motorola | Droid X | Colorado |
| 30 | 17:19:36 | en-US | RIM OS | RIM | 9650 | Massachusetts |
| 30 | 17:17:18 | en-US | RIM OS | RIM | 9650 | Massachusetts |
| 30 | 17:16:40 | en-US | RIM OS | RIM | 9650 | Massachusetts |
| 43 | 00:44:46 | en-US | RIM OS | RIM | 9330 | Massachusetts |
| 45 | 20:44:41 | en-US | RIM OS | RIM | 9330 | Massachusetts |
| 45 | 21:24:03 | en-US | Android | Samsung | SCH-i500 | California |
| 45 | 21:08:43 | en-US | Android | Samsung | SCH-i500 | Illinois |
| 45 | 20:01:50 | en-US | Android | Samsung | SCH-i500 | New Jersey |
| 49 | 03:05:50 | en-US | Android | LG | VS740 | New York |
| 59 | 01:23:42 | en-US | Android | LG | VS660 | Nevada |

### FIGURE 28-3

## Creating a Hive Application

The Data Analytics and Processing workload includes a number of project templates for you to use. Use the File . New . Project to open the New Project dialog. Then navigate on the left side to Azure Data Lake . HIVE (HDInsight). You should see the dialog that appears in Figure 28-4.

![](img/4b094f2fedf2a850ca45ab75a3c83389_857_0.png)

### FIGURE 28-4

There is a Hive Sample template for you to play with, but for this example, choose Hive Application. Give the project a name and location and click OK.

The resulting project is quite spartan, as you can see from Figure 28-5. There is nothing more than an HQL file, which also opens by default.

![](img/4b094f2fedf2a850ca45ab75a3c83389_858_0.png)

### FIGURE 28-5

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

This script will be used to demonstrate the basic execution of a Hive query and to see the different output that is available. The functionality of the query is relatively simple. First, it drops a table called log4jLogs. Next it creates an external table of the same name. This table is defined with a number of string columns where each column is delimited by a space. The source for this table is text files found in /example/data/. This directory is included with the generic HDInsight cluster, and it contains a file called sample.log which is generated by log4j, a Java logging engine.

Just so that it’s clear, the creation of the external data adds the metadata for the table into HDInsight, and that metadata contains a reference to the source link. The external table is not modified as part of this process. Correspondingly, the `DROP TABLE` statement only deletes the metadata. The underlying files remain untouched.

To submit the query for execution, you can simply click on the Submit button. This submits the statements as a batch to HDInsight for execution. The particular cluster to which the job is submitted can be changed by selecting the desired target from the dropdown to the right of the Submit button.

If the query is a little more complex, then instead of just clicking on Submit, you can click on the dropdown to the right of Submit. This exposes the Advanced option, which gives you more choices to provide with the submission. The dialog that is shown in Figure 28-6 illustrates the available options.

![](img/4b094f2fedf2a850ca45ab75a3c83389_859_0.png)

### FIGURE 28-6

You can specify the name of the script that is provided to HDInsight, the command-line arguments, a set of key/value pairs that can be accessed by the script, and a directory into which status information for the job will be placed.

When the job is submitted, the Job Summary screen appears, similar to what is shown in Figure 28-7.

![](img/4b094f2fedf2a850ca45ab75a3c83389_860_0.png)

### FIGURE 28-7

As the job is running, the state of the job will change from initializing to running to completed. Once completed, you have access to a number of different output options. First, to see the results from executing the batch, click on the Job Output link at the bottom. The results for the sample query are shown in Figure 28-8. To be clear (since the word “ERROR” appears in the output), the original query was designed to parse the log file and count the number of times the string [ERROR] appears as the fourth word in any line within any file that has an extension of .log. You can download these results by clicking on the Download File button.

![](img/4b094f2fedf2a850ca45ab75a3c83389_861_0.png)

### FIGURE 28-8

The Job Query link in Figure 28-7 takes you to the batch of statements that were executed as part of this job. The Job Log link shows the log generated when the batch was executing. And the View Yarn Logs link will generate the YARN logs and store them in the storage account associated with your HDInsight cluster.

## Creating a Pig Application

What you find as you create different HDInsight applications is that the basic flow is the same. What changes is the language that is used to define the job that is executed within HDInsight. The Apache Pig application is a good example, albeit with just enough extras to be worth looking at even if you're only writing Hive queries.

The creation of the project is pretty much the same as the Hive application. The difference is that instead of choosing Hive . Hive Application in the New Project dialog, you select Pig . Pig Application. The resulting project is just as barren, but instead of a script.hql file, a script.pig file is generated.

Add the following code to the file:

```
LOGS = LOAD 'wasbs://example/data/sample.log';
LEVELS = foreach LOGS generate
REGEX_EXTRACT($0, ' (TRACE|DEBUG|INFO|WARN|ERROR|FATAL) ',

```
