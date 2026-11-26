

4. When is it more advantageous to create a temporary SAS data set rather than a permanent SAS data set?

a. When the external file on which the data set is based might change between SAS sessions.

b. When the external file on which the data set is based does not change between SAS sessions.

c. When the data set is needed for more than one SAS session.

d. When you are converting raw numeric values to SAS data values.

5. When you compare the technique of using multiple DATASETS procedures to using a single DATASETS procedure to modify the descriptor portion of a data set, which is true?

a. One-step DATASETS procedure results in an increase in I/O operations.

b. Multiple DATASETS procedures result in a decrease in I/O operations.

c. A one-step DATASETS procedure results in a decrease in CPU usage.

d. Multiple DATASETS procedures result in a decrease in CPU usage.

| Section | Page |
|---------|------|
| Overview | 810 |
|  Introduction | 810 |
|  Objectives | 811 |
|  Prerequisites | 811 |
| Avoiding Unnecessary Sorts | 812 |
|  Overview | 812 |
|  Using BY-Group Processing with an Index | 812 |
|  Comparative Example: Using BY-Group Processing with an Index to Avoid a Sort | 813 |
|  Using the NOTSORTED Option | 814 |
|  Example | 814 |
|  Using FIRST. and LAST. | 816 |
|  Example | 817 |
|  Using the GROUPFORMAT Option | 817 |
|  Example | 818 |
|  Using the CLASS Statement | 819 |
|  Example | 820 |
|  Comparative Example: Using a BY or CLASS Statement to Avoid a Sort | 821 |
|  Using the SORTEDBY= Data Set Option | 823 |
|  Example | 824 |
| Using a Threaded Sort | 825 |
|  Overview | 825 |
|  Using the CPUCOUNT= System Option | 826 |
| Calculating and Allocating Sort Resources | 826 |
|  Sort Space Requirements | 826 |
|  Example | 827 |
|  Using the SORTSIZE= Option | 828 |
| Handling Large Data Sets | 830 |
|  Dividing a Large Data Set | 830 |
|  Comparative Example: Dividing and Sorting a Large Data Set 1 | 830 |
|  Comparative Example: Dividing and Sorting a Large Data Set 2 | 835 |
|  Using the TAGSORT Option | 840 |
|  Example | 841 |
| Removing Duplicate Observations Efficiently | 841 |
|  Overview | 841 |
|  Using the `EQUALS | NOEQUALS` Option | 846 |
|  Example | 846 |
|  Using FIRST. and LAST. Processing in the DATA Step | 848 |
|  Comparative Example: Removing Duplicate Observations Efficiently | 849 |
|  Additional Features | 851 |
|   Selecting a Host Sort Utility | 851 |
|   Using the SORTPGM= System Option | 851 |
|   Using the SORTCUTP= System Option | 852 |
|   Using the SORTCUT= System Option | 852 |
|   Using the SORTNAME= System Option | 853 |
|   Example | 853 |
|  Summary | 854 |
|  Avoiding Unnecessary Sorts | 854 |
|  Using a Threaded Sort | 854 |
|  Calculating and Allocating Sort Resources | 855 |
|  Handling Large Data Sets | 855 |
|  Removing Duplicate Observations Efficiently | 856 |
|  Additional Features | 856 |
|  Quiz | 856 |

## Overview

### Introduction

Sometimes you need to group observations by the values of a particular variable or order the observations in a particular way, such as alphabetically, in order to

- reorder the data for reporting
- reduce data retrieval time
- enable BY-group processing in both DATA and PROC steps.

The SORT procedure is one technique that can be used to group or order data. However, the SORT procedure can use a high volume of resources. When using PROC SORT to sort an uncompressed data file and replace it with the sorted version, SAS requires enough space in the data library to hold two copies of the data file, plus a workspace that is approximately two to four times the size of the data file.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_825_0.png)

In some cases, you might be able to use techniques other than the SORT procedure to group or order observations. In other cases, you might be able to use options or techniques with the SORT procedure that enable you to minimize resource usage.

Note: This chapter does not cover the SAS Scalable Performance Data Engine (SAS SPD Engine). For details about using the SAS SPD Engine to improve performance, see the SAS documentation.

### Objectives

In this chapter, you learn to

- apply techniques that enable you to avoid unnecessary sorts
- calculate and allocate sort resources
- use strategies for sorting large data sets
- eliminate duplicate observations efficiently.

### Prerequisites

Before beginning this chapter, you should complete the following chapters:

- Part 1: SQL Processing with SAS
  - "Performing Queries Using PROC SQL" on page 4
  - "Performing Advanced Queries Using PROC SQL" on page 29
  - "Combining Tables Horizontally Using PROC SQL" on page 86
  - "Combining Tables Vertically Using PROC SQL" on page 132
  - "Creating and Managing Tables Using PROC SQL" on page 175
  - "Creating and Managing Indexes Using PROC SQL" on page 238
  - "Creating and Managing Views Using PROC SQL" on page 260
  - "Managing Processing Using PROC SQL" on page 278
- Part 3: Advanced SAS Programming Techniques
  - "Creating Samples and Indexes" on page 470
  - "Combining Data Vertically" on page 502
  - "Combining Data Horizontally" on page 534
  - "Using Lookup Tables to Match Data" on page 580
  - "Formatting Data" on page 626
  - "Modifying SAS Data Sets and Tracking Changes" on page 656
- Part 4: Optimizing SAS Programs
  - "Introduction to Efficient SAS Programming" on page 701
  - "Controlling Memory Usage" on page 711
  - "Controlling Data Storage Space" on page 730
  - "Using Best Practices" on page 766

## Avoiding Unnecessary Sorts

### Overview

In some cases you can avoid a sort by using

- BY-group processing with an index
- BY-group processing with the NOTSORTED option
- a CLASS statement
- the SORTEDBY= data set option.

### Using BY-Group Processing with an Index

BY-group processing is a method of processing observations from one or more SAS data sets that are grouped or ordered by the values of one or more common variables. You can use BY-group processing in both DATA steps and PROC steps.

```
General form, BY statement:
BY variable(s);
where
variable(s)
names each variable by which the data set is sorted or indexed.
```

The most common use of BY-group processing in the DATA step is to combine two or more SAS data sets by using the BY statement with a SET, MERGE, UPDATE, or MODIFY statement. When you use a BY statement with a SET, MERGE, or UPDATE statement, the data sets must first be ordered on the values of the BY variable unless you index the data sets. You can also use the NOTSORTED option in the BY statement with a SET statement.

When BY-group processing is used with an index that is based on one of the BY variables, the data can be sequenced without using the SORT procedure. The data can be sequenced by different variables if multiple indexes are used. Because indexes are updated automatically, there is no need to re-sort a data set when observations are modified or added.

However, using BY-group processing with an index has two disadvantages:

- It is generally less efficient than sequentially reading a sorted data set because processing BY groups typically means retrieving the entire file.
- It requires storage space for the index.

Note: A BY statement does not use an index if the BY statement includes the DESCENDING or NOTSORTED option or if SAS detects that the data file is physically stored in sorted order on the BY variables.

Note: If you use a MODIFY statement, the data does not need to be ordered. However, your program might run more efficiently with ordered data.

