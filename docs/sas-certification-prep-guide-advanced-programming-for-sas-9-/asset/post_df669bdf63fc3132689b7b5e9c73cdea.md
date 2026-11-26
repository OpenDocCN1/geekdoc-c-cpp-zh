
## Figure 23.1 Partial PROC CONTENTS Output

| Data Set Name | COMPANY.TRANSACTIONS | Observations | 5504 |
| Member Type | DATA | Variables | 3 |
| Engine | V9 | Indexes | 0 |
| Created | 22:55 Friday, May 2, 2004 | Observation Length | 32 |
| Last Modified | 22:55 Friday, May 2, 2004 | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | YES |
| Label | | | |
| Data Representation | WINDOWS | | |
| Encoding | wlatin1 Western (Windows) | | |

| Sort Information |
| Sortedby | Invoice |
| Validated | NO |
| Character Set | ANSI |

Note: Most SAS procedures and subsystems check the order of the data as it is processed unless the Validated sort flag is set on the file.

## Example

Suppose you want to create a sorted SAS data set from an external file that contains invoice information. The external file is already sorted by invoice number.

You can use the SORTEDBY= data set option to indicate the data are sorted by the value of Invoice.

```
data company.transactions (sortedby=invoice);
   infile extdata;
   input Invoice 1-4 Item $6-20 Amount comma 6.;
run;
```

When the company.transactions data set is created, the sort information is stored with it. PROC SORT checks the sort information before it sorts a data set so that data is not re-sorted unnecessarily. If you attempt to re-sort the data, the log indicates that the data set is already sorted and that no additional sorting occurred.

```
proc sort data=company.transactions;
   by invoice;
run;
```

## Table 23.6 SAS Log

```
667 proc sort data=work.transactions;
668 by invoice;
669 run;

NOTE: Input data set is already sorted, no sorting done.
NOTE: PROCEDURE SORT used (Total process time):
real time 0:07 seconds
cpu time 0:03 seconds
```

> Note: You can specify SORTEDBY= NULL to remove the Sorted flag. The Sorted flag is also removed if you change or add any values of the variables by which the data set is sorted.

## Using a Threaded Sort

### Overview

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

## Using the CPUCOUNT= System Option

The performance of threaded sorting is affected by the value of the CPUCOUNT= system option. CPUCOUNT= specifies the number of processors that thread-enabled applications should assume will be available for concurrent processing. SAS uses this information to determine how many threads to start, not to restrict the number of CPUs that will be used.

General form, CPUCOUNT= system option:

```
CPUCOUNT = n | ACTUAL;
```

where

- n is a number from 1 to 1024 that indicates how many CPUs SAS will assume are available for use by thread-enabled applications.
- ACTUAL causes SAS to detect how many CPUs are available for a specific session.

> CAUTION:
> Setting CPUCOUNT= to a number greater than the actual number of available CPUs might result in reduced overall performance.

> Note: For more information about the CPUCOUNT= system option and other options that are relevant to SAS threading technology, see the SAS documentation.

## Calculating and Allocating Sort Resources

### Sort Space Requirements

When using PROC SORT to sort an uncompressed data file and replace it with the sorted version, SAS requires enough space in the data library for two copies of the data file that is being sorted as well as additional workspace.

In releases before SAS 9, the workspace required for an uncompressed data file is approximately three to four times the size of the data file. Beginning with SAS 9, the workspace required for an uncompressed data file is approximately twice the size of the data file if the sorted data set is replacing the original. The workspace can be allocated in memory and/or on disk as a utility file, depending on the sort utility and on the options chosen.

You can use the following formula to calculate the amount of workspace that the SORT procedure requires:

Formula for calculating the amount of workspace needed to sort a SAS data set:

bytes required = (key-variable-length + observation-length) * number-of-observations * 4

where key-variable-length is the length of all key variables added together. observation-length is the maximum observation length. number-of-observations is the number of observations.

Note: The multiplier 4 applies only to utility files used in releases before SAS 9 when PROC SORT needs to use disk space in order to sort the data. For in-memory sorting and sorting with SAS 9 and later, the multiplier is 2 or less.

## Example

Suppose you want to submit the following program under SAS 9:

```
proc sort data=company.customers;
   by customer_group customer_lastname;
run;
```

You can use the CONTENTS procedure or the DATASETS procedure to obtain the information that is required for the calculation.

## Figure 23.2 Partial PROC CONTENTS Output

| Data Set Name | COMPANY.CUSTOMER_DIM | Observations | 17157 |
| Member Type | DATA | Variables | 11 |
| Engine | V9 | Indexes | 0 |
| Created | Tuesday, April 26, 2011 03:29:55 PM | Observation Length | 208 |
| Last Modified | Tuesday, April 26, 2011 03:29:55 PM | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | YES |
| Label | | | |
| Data Representation | WINDOWS_32 | | |
| Encoding | wlatin1 Western (Windows) | | |

| # | Variable | Type | Len | Format |
|---|---|---|---|---|
| 11 | Customer_Age | Num | 3 | |
| 8 | Customer_Age_Group | Char | 12 | |
| 7 | Customer_BirthDate | Num | 8 | DATE9. |
| 2 | Customer_Country | Char | 2 | $COUNTRY. |
| 5 | Customer_FirstName | Char | 20 | |
| 3 | Customer_Gender | Char | 1 | $GENDER. |
| 10 | Customer_Group | Char | 40 | |
| 1 | Customer_ID | Num | 8 | 12. |
| 6 | Customer_LastName | Char | 30 | |
| 4 | Customer_Name | Char | 40 | |
| 9 | Customer_Type | Char | 40 | |

In this case, the amount of workspace needed to sort the data set is 48,575,160 bytes.

```
48,575,160 bytes=(70+200)*89954*2
```

Note: The SORT procedure is very I/O intensive. If the file that you are sorting is located in the Work library, all of the I/O for the procedure takes place on the file system in which the Work library is stored because, by default, the utility files that the SORT procedure creates are created in the Work library. Beginning with SAS 9, you can use the UTILLOC= system option to specify one or more file systems in which utility files can be stored. For information about the UTILLOC= option, see the SAS documentation.

## Using the SORTSIZE= Option

The SORTSIZE= system option or procedure option specifies how much memory is available to the SORT procedure. Specifying the SORTSIZE= option in the PROC SORT statement temporarily overrides the SAS system option SORTSIZE=.
