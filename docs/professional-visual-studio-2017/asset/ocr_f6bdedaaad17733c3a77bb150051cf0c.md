```
1)
    as LOGLEVEL;
FILTEREDLEVELS = FILTER LEVELS by LOGLEVEL is not null;
GROUPEDLEVELS = GROUP FILTEREDLEVELS by LOGLEVEL;
FREQUENCIES = foreach GROUPEDLEVELS generate group as
    LOGLEVEL,
    COUNT(FILTEREDLEVELS.LOGLEVEL) as COUNT;
RESULT = order FREQUENCIES by COUNT desc;
DUMP RESULT;
```

The language used in this application is (I kid you not) Pig Latin. The above script loads the `sample.log` file from storage. It then transforms the contents of the log file, extracting the log levels, removing levels that are null, and then grouping and counting the number of log entries for each level. When you are finished with this script, submit it to HDInsight for execution. The Job Summary screen appears. When complete, you can use the links at the bottom of the screen to view the logs and the output. However, compared to Figure 28-7, there is a significant addition to the Job Summary, as seen in Figure 28-9.

![](bbox=[0.12, 0.46, 0.88, 0.81])

# FIGURE 28-9

On the right side of the screen, once the job has completed, a visual representation appears of the steps that were part of the job. On the