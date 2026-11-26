
When match-merging, use the MERGE statement rather than the SET statement to combine data sets.

Syntax: DATA step for match-merging:

```
DATA output.SAS-data-set;
   MERGE SAS-data-set-1 SAS-data-set-2;
   BY <DESCENDING> variable(s);
```

RUN:

- output.SAS-data-set names the data set to be created.
- SAS-data-set-1 and SAS-data-set-2 specify the data sets to be read.
- variable(s) in the BY statement specifies one or more variables whose values are used to match observations.
- DESCENDING indicates that the input data sets are sorted in descending order (largest to smallest numerically, or reverse alphabetical for character variables) by the variable that is specified. If you have more than one variable in the BY statement, DESCENDING applies only to the variable that immediately follows it. The default sort order is ASCENDING.

TIP Each input data set in the MERGE statement must be sorted in order of the values of the BY variable or variables, or it must have an appropriate index. Each BY variable must have the same type in all data sets to be merged.

## How Match-Merging Selects Data

During match-merging SAS sequentially checks each observation of each data set to see whether the BY values match and then writes the combined observation to the new data set.

```
data merged;
   merge a b;
   by num;
run;
```

### Figure 10.6 How Match-Merging Selects Data

| Num | VarA |
|---|---|
| 1 | A1 |
| 2 | A2 |
| 3 | A3 |

| Num | VarB |
|---|---|
| 1 | B1 |
| 2 | B2 |
| 4 | B3 |

| Num | VarA | VarB |
|---|---|---|
| 1 | A1 | B1 |
| 2 | A2 | B2 |
| 3 | A3 | |
| 4 | | B3 |

Basic DATA step match-merging produces an output data set that contains values from all observations in all input data sets. You can add statements and options to select only matching observations.

If your input data set does not have any observations for a value of the BY variable, then the observations in the output data set will contain missing values. The missing values are for the variables that are unique to the input data set.

TIP In match-merging, often one data set contains unique values for the BY variable and other data sets contain multiple values for the BY variable.

## Example: Using Match-Merging to Combine Data Sets

The data sets Cert.Demog and Cert.Visit have been sorted as follows:

```
proc sort data=cert.demog;
   by id;
   run;
proc print data=cert.demog;
   run;
```

### Figure 10.7 HTML Output: Sorting Cert.Demog

| Obs | ID | Age | Sex | Date |
|---|---|---|---|---|
| 1 | A001 | 21 | m | 05/22/07 |
| 2 | A002 | 32 | m | 06/15/06 |
| 3 | A003 | 24 | f | 08/17/07 |
| 4 | A004 | . | . | 01/27/06 |
| 5 | A005 | 44 | f | 02/24/05 |
| 6 | A007 | 39 | m | 11/1/05 |

```
proc sort data=cert.visit;
   by id;
   run;
proc print data=cert.visit;
   run;
```

### Figure 10.8 HTML Output: Sorting Cert.Visit

| Obs | ID | Visit | SysBP | DiasBP | Weight | Date |
|---|---|---|---|---|---|---|
| 1 | A001 | 1 | 140 | 85 | 195 | 11/05/09 |
| 2 | A001 | 2 | 138 | 90 | 198 | 10/13/09 |
| 3 | A001 | 3 | 145 | 95 | 200 | 07/04/09 |
| 4 | A002 | 1 | 121 | 75 | 168 | 04/14/09 |
| 5 | A003 | 1 | 118 | 68 | 125 | 08/12/09 |
| 6 | A003 | 2 | 112 | 65 | 123 | 08/21/09 |
| 7 | A004 | 1 | 143 | 86 | 204 | 03/30/09 |
| 8 | A005 | 1 | 132 | 76 | 174 | 02/27/09 |
| 9 | A005 | 2 | 132 | 78 | 175 | 07/11/09 |
| 10 | A005 | 3 | 134 | 78 | 176 | 04/16/09 |
| 11 | A008 | 1 | 126 | 80 | 182 | 05/22/09 |

You can then submit this DATA step to create Work.Merged by merging Cert.Demog and Cert.Visit according to values of the variable ID.

```
data work.merged;
merge cert.demog cert.visit;
by id;
run;
proc print data=work.merged;
run;
```

Note: All observations, including unmatched observations and observations that have missing data, are written to the output data set.

### Figure 10.9 HTML Output: Match-Merging Output

| Obs | ID | Age | Sex | Date | Visit | SysBP | DiasBP | Weight |
|---|---|---|---|---|---|---|---|---|
| 1 | A001 | 23 | M | 11/05/09 | 1 | 140 | 85 | 195 |
| 2 | A001 | 38 | M | 10/13/09 | 2 | 138 | 90 | 198 |
| 3 | A001 | 35 | M | 07/04/09 | 3 | 145 | 95 | 200 |
| 4 | A002 | 22 | M | 04/14/09 | 1 | 121 | 75 | 168 |
| 5 | A003 | 38 | F | 08/12/09 | 1 | 118 | 68 | 125 |
| 6 | A003 | 41 | F | 08/21/09 | 2 | 112 | 65 | 123 |
| 7 | A004 | 26 | | 03/30/09 | 1 | 143 | 86 | 204 |
| 8 | A005 | 33 | F | 02/27/09 | 1 | 136 | 76 | 174 |
| 9 | A005 | 31 | F | 07/11/09 | 2 | 132 | 78 | 175 |
| 10 | A005 | 29 | F | 04/16/09 | 3 | 134 | 78 | 176 |
| 11 | A007 | 39 | M | 11/11/05 | . | . | . | . |
| 12 | A008 | 26 | | 05/22/09 | 1 | 126 | 80 | 182 |

## Example: Merge in Descending Order

The example above illustrates merging two data sets that are sorted in ascending order of the BY variable ID. To sort the data sets in descending order and then merge them, you can submit the following program.

```
proc sort data=cert.demog;
by descending id;
run;
proc sort data=cert.visit;
by descending id;
run;
data work.merged;
merge cert.demog cert.visit;
by descending id;
run;
proc print data=work.merged;
run;
```

Note: Specify the DESCENDING option in the BY statements in both the PROC SORT steps and the DATA step. If you omit the DESCENDING option in the DATA step, you generate error messages about improperly sorted BY variables.

### Figure 10.10 HTML Output: Merge in Descending Order

| Obs | ID | Age | Sex | Date | Visit | SysBP | DiasBP | Weight |
|---|---|---|---|---|---|---|---|---|
| 1 | A008 | 26 | M | 05/22/09 | 1 | 126 | 80 | 182 |
| 2 | A007 | 39 | M | 11/11/05 | . | . | . | . |
| 3 | A005 | 44 | F | 02/24/05 | . | . | . | . |
| 4 | A005 | 33 | | 02/27/09 | 1 | 136 | 76 | 174 |
| 5 | A005 | 31 | | 07/11/09 | 2 | 132 | 78 | 175 |
| 6 | A005 | 29 | | 04/16/09 | 3 | 134 | 78 | 176 |
| 7 | A004 | | | 01/27/06 | . | . | . | . |
| 8 | A004 | 26 | | 03/30/09 | 1 | 143 | 86 | 204 |
| 9 | A003 | 24 | F | 08/17/07 | . | . | . | . |
| 10 | A003 | 38 | | 08/12/09 | 1 | 118 | 68 | 125 |
| 11 | A003 | 41 | | 08/21/09 | 2 | 112 | 65 | 123 |
| 12 | A002 | 32 | M | 06/15/06 | . | . | . | . |
| 13 | A002 | 22 | | 04/14/09 | 1 | 121 | 75 | 168 |
| 14 | A001 | 21 | M | 05/22/07 | . | . | . | . |
| 15 | A001 | 23 | | 11/05/09 | 1 | 140 | 85 | 195 |
| 16 | A001 | 38 | | 10/13/09 | 2 | 138 | 90 | 198 |
| 17 | A001 | 35 | | 07/04/09 | 3 | 145 | 95 | 200 |

## Match-Merge Processing

### The Basics of Match-Merge Processing

The match-merging examples in this book are straightforward. However, match-merging can be more complex, depending on your data and on the output data set that you want to create. To predict the results of match-merges correctly, you need to understand how the DATA step performs match-merges.

When you submit a DATA step, it is processed in two phases:

- the compilation phase, in which SAS checks the syntax of the SAS statements and compiles them (translates them into machine code). During this phase, SAS also sets up descriptor information for the output data set and creates the PDV.
- the execution phase in which the DATA step reads data and executes any subsequent programming statements. When the DATA step executes, data values are read into the appropriate variables in the PDV. Then, the variables are written to the output data set as a single observation.

### The Compilation Phase: Setting Up a New Data Set

To prepare to merge data sets, SAS does the following:

- reads the descriptor portions of the data sets that are listed in the MERGE statement
- reads the rest of the DATA step program
- creates the PDV for the merged data set
- assigns a tracking pointer to each data set that is listed in the MERGE statement

If there are variables with the same name in more than one data set, then the variable from the first data set (the order in which the data sets are listed in the MERGE statement) determines the length of the variable.

### Figure 10.11 The Compilation Phase: Setting Up the New Data Set

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_180_0.png)

After reading the descriptor portions of the data sets Clients and Amounts, SAS does the following:

- 1. creates a PDV for the new Claims data set. The PDV contains all variables from the two data sets. Note that although Name appears in both input data sets, it appears in the PDV only once.
- 2. assigns tracking pointers to Clients and Amounts.

### The Execution Phase: Match-Merging Observations

After compiling the DATA step, SAS sequentially match-merges observations by moving the pointers down each observation of each data set and checking to see whether the BY values match.

- If the BY values match, the observations are read into the PDV in the order in which the data sets appear in the MERGE statement. Values of any same-named variable
