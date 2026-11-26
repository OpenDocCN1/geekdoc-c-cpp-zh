# Table 23.6 SAS Log

```
667 proc sort data=work.transactions;
668 by invoice;
669 run;

NOTE: Input data set is already sorted, no sorting done.
NOTE: PROCEDURE SORT used (Total process time):
real time 0:07 seconds
cpu time 0:03 seconds
```

> Note: You can specify SORTEDBY= NULL_ to remove the Sorted flag. The Sorted flag is also removed if you change or add any values of the variables by which the data set is sorted.

# Using a Threaded Sort

# Overview

Threaded processing takes advantage of multiple CPUs by executing multiple threads in parallel (parallel processing). Threaded procedures are completed in less real time than if each task were handled sequentially, although the CPU time is generally increased.

Beginning with SAS 9, the SORT procedure can take advantage of threaded processing. A thread is a single, independent flow of control through a program or within a process.

Threaded sorting is enabled or disabled by using the SAS system option THREADS | NOTHREADS or the THREADS | NOTHREADS procedure option.

```
General form, SORT procedure with the THREADS | NOTHREADS option:
PROC SORT SAS-data-set-name THREADS | NOTHREADS;
where
SAS-data-set-name
is a valid SAS data set name.
THREADS
enables threaded sorting.
NOTHREADS
disables threaded sorting.
```

> Note: The THREAD | NOTHREADS procedure option overrides the value of the SAS system option THREADS | NOTHREADS. For information about the THREADS | NOTHREADS system option, see the SAS documentation.

When a threaded sort is used, the observations in the input data set are divided into equal temporary subsets, based on the number of processors that are allocated to the SORT procedure. Each subset is then sorted on a different processor. The sorted subsets are then interleaved to re-create the sorted version of the input data set.