```
import textfile=\mylog to log\example;
run;
list /levels=all;
list;
replay logs;
run;
quit;
ods html close;
```

# Output 9.3: The Text File as It Appears in the Document Listing and Printed Out

| | |
|---|---|
| Listing of: \Mylib.Sat\ | |
| Order by: Insertion | |
| Number of levels: All | |
| Obs | Path | Type |
| 1 | \summaries#1 | Dir |
| 2 | \logs#1 | Dir |
| 3 | \logs#1example#1 | Batch |

```
NOTE: PROCEDURE PRINTTO used (Total process time):
      real time           0.00 seconds
      cpu time            0.01 seconds

462  ods document name=mylib.sat(write) dir=(path=\summaries label='Routine Summaries');
463  /* some summary data/checking code */
464  proc means data=sat_scores mean nmiss max min;
465    class gender year test;
466    var satScore;
467  run;
468
NOTE: There were 108 observations read from the data set WORK.SAT_SCORES.
NOTE: PROCEDURE MEANS used (Total process time):
      real time           0.03 seconds
      cpu time            0.03 seconds

469  proc freq data=sat_scores;
470    table gender year test;
471  run;

NOTE: There were 108 observations read from the data set WORK.SAT_SCORES.
NOTE: PROCEDURE FREQ used (Total process time):
      real time           0.05 seconds
      cpu time            0.01 seconds

472  ods document close;
473  proc printto;
```

Notice that the imported log is a type of object that we have not encountered before, a batch object. The batch type is just another type of output object. In fact, you can add titles and footnotes as well as object notes to it before reprinting, as shown in Program 9.6.