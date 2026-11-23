was designed to parse the log file and count the number of times the string [ERROR] appears as the fourth word in any line within any file that has an extension of .log. You can download these results by clicking on the Download File button.

![](bbox=[0.35, 0.19, 0.65, 0.4])

# FIGURE 28-8

The Job Query link in Figure 28-7 takes you to the batch of statements that were executed as part of this job. The Job Log link shows the log generated when the batch was executing. And the View Yarn Logs link will generate the YARN logs and store them in the storage account associated with your HDInsight cluster.

# Creating a Pig Application

What you find as you create different HDInsight applications is that the basic flow is the same. What changes is the language that is used to define the job that is executed within HDInsight. The Apache Pig application is a good example, albeit with just enough extras to be worth looking at even if you're only writing Hive queries.

The creation of the project is pretty much the same as the Hive application. The difference is that instead of choosing Hive . Hive Application in the New Project dialog, you select Pig . Pig Application. The resulting project is just as barren, but instead of a script.hql file, a script.pig file is generated.

Add the following code to the file:

```
LOGS = LOAD 'wasbs://example/data/sample.log';
LEVELS = foreach LOGS generate
REGEX_EXTRACT($0, ' (TRACE|DEBUG|INFO|WARN|ERROR|FATAL) ',

```