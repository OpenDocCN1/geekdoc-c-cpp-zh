
## Processing Generation Data Sets

### Overview

Once you have a generation group that contains more than one generation data set, you might want to select a particular data set to process. To select a particular generation, you use the `GENNUM=` data set option.

General form, GENNUM= data set option:
`GENNUM=n`

where
n specifies a particular historical version of a data set:

- n>0 is an absolute reference to a historical version by its generation number.
- n<0 is a relative reference to a historical version.
- n=0 is the current version.

### Examples

To print the current version of the data, you do not need to use the GENNUM= option. Simply use

```
proc print data=year;
run;
```

To print the youngest historical version, you can either specify the relative or absolute reference on the GENNUM= option, as shown:

```
proc print data=year(gennum=4); /*absolute reference*/
run;
```

or

```
proc print data=year(gennum=-1); /*relative reference*/
run;
```

You can also view information about a specific generation using the GENNUM= option with PROC CONTENTS, as shown:

```
proc contents data=year(gennum=-1); /*relative reference*/
run;
```

Now that you have seen a few examples of using the GENNUM= option, consider how generation numbers change.

## How Generation Numbers Change

When you use the GENNUM= option, you can refer to either the absolute or relative generation number. It's helpful to understand how generation numbers change so that you can identify the generation you want to process.

First, consider how SAS names generation data sets. The first time a data set with generations in effect is replaced, SAS keeps the replaced data set and appends a four-character version number to its member name, which includes the pound symbol (#) and a three-digit number. That is, for a data set named A, the replaced data set becomes A#001. When the data set is replaced for the second time, the replaced data set becomes A#002. That is, A#002 is the version that is chronologically closest to the base version. The table below shows the result after three replacements.

| Data Set Name | Explanation |
|---|---|
| A | base (current) version |
| A#003 | most recent (youngest) historical version |
| A#002 | second most recent historical version |
| A#001 | oldest historical version |

The limit for version numbers that SAS can append is #999. After 1000 replacements, SAS rolls over the youngest version number to #000.

Now we will consider how absolute and relative generation numbers (specified on the GENNUM= option) change. Each time SAS creates a new generation, the absolute generation number increases sequentially. As older generations are deleted, their absolute generation numbers are retired.

In contrast, the relative generation number always refers to generations in relation to the base generation. The base or current generation is always 0 and -1 is the youngest historical version.

The following table shows data set names and their absolute and relative GENNUM= numbers.

### Table 18.6 Data Set Names with GENNUM= Numbers

| Iteration | SAS Code | Data Set Names | GENNUM=Absolute Reference | GENNUM=Relative Reference | Explanation |
|---|---|---|---|---|---|
| 1 | data Year (genmax=3); | Year | 1 | 0 | The data set Year is created, and three generations are requested. |
| 2 | data Year; | Year Year#001 | 2 1 | 0 -1 | Year is replaced. Year from iteration 1 is renamed Year#001. |
| 3 | data Year; | Year Year#002 Year#001 | 3 2 1 | 0 -1 -2 | Year is replaced. Year from iteration 2 is renamed Year#002. |
| 4 | data Year; | Year Year#003 Year#002 | 4 3 2 | 0 -1 -2 | Year is replaced. Year from iteration 3 is renamed Year#003. Year#001 from iteration 1, which is the oldest, is deleted. |
| 5 | data Year (genmax=2); | Year Year#004 | 5 4 | 0 -1 | Year is replaced, and the number of generations is changed to 2. Year from iteration 4 is renamed Year#004. The two oldest versions are deleted. |

You have learned that you use PROC DATASETS to initiate generation data sets on an existing SAS data set. Once you have created generation data sets, you can use PROC DATASETS to perform management tasks such as

- deleting all or some of the generations
- renaming an entire generation group or any member of the group to a new base name.

General form, PROC DATASETS with the CHANGE and DELETE statements:

```
PROC DATASETS LIB=libref<NOLIST>;
   CHANGE SAS-data-set<(GENNUM=n)>=new-data-set-name;
   DELETE SAS-data-set<(GENNUM=n | HIST | ALL)>;
QUIT;
```

- where
- libref: is the library that contains the data you want to modify.
- NOLIST: suppresses the directory listing.
- SAS-data-set: is the name of the SAS data set you want to change or delete.
- new-data-set-name: is the new name for the SAS data set in the CHANGE statement.
- n: is the absolute or relative reference to a generation number.
- HIST: refers to all generations except the base version.
- ALL: refers to the base version and all generations.

### Examples

The following code uses the CHANGE statement to rename the data set SalesData to Sales. If generations have been created, the base name of all generations will be renamed.

```
proc datasets library=quarter1 nolist;
   change salesData=sales;
quit;
```

The following code uses the GENNUM= option to rename only the second historical data set:

```
proc datasets library=quarter1 nolist;
   change sales(gennum=2)=newsales;
quit;
```

The following code deletes one historical version. This action might leave a hole in the generation group.

```
proc datasets library=quarter1 nolist;
   delete newsales(gennum=1);
quit;
```

When you use the GENNUM= option with the DELETE statement, you can use the HIST and ALL keywords. The following code uses the HIST keyword to delete all of the historical versions:

```
proc datasets library=quarter1 nolist;
   delete newsales(gennum=HIST);
quit;
```

The following code uses the ALL keyword in the GENNUM= option to delete all of the SAS data sets in a generation group:

```
proc datasets library=quarter1 nolist;
   delete newsales(gennum=ALL);
quit;
```

For more information about using the DATASETS procedure to process data, see the SAS documentation.

## Summary

## Contents

This section contains the following topics.

- "Text Summary" on page 691
- "Syntax" on page 692
- "Sample Programs" on page 693
- "Points to Remember" on page 694

## Using the MODIFY Statement

When you use the MODIFY statement to modify a SAS data set, SAS does not create a second copy of the data as it does when you use the SET, MERGE, or UPDATE statements. The descriptor portion of the SAS data set stays the same and the updated observation is written to the data set in the location of the original observation.

### Modifying All Observations in a SAS Data Set

You can use the MODIFY statement with an assignment statement to modify all the observations for a variable in a SAS data set.

### Modifying Observations Using a Transaction Data Set

To modify a master data set using a transaction data set, you use the MODIFY statement with a BY statement to specify the variable you want to use to match. When you use the MODIFY/BY statements, SAS uses a dynamic WHERE clause to locate observations in the master data set. You can specify how missing values in the transaction data set are handled by using the UPDATEMODE= option in the MODIFY statement.

### Modifying Observations Located by an Index

You can use the MODIFY statement with the KEY= option to name a simple or composite index for the SAS data set that is being modified. The KEY= argument retrieves observations from the SAS data file based on index values that are supplied by like-named variables in a transaction data set. If you have contiguous duplicates in the transaction data set such that there is no match in the master data set, you can use the UNIQUE option to cause a KEY= search to always begin at the top of the index file for each duplicate transaction.

### Controlling the Update Process

The way SAS writes observations to a SAS data set when the DATA step contains a MODIFY statement depends on whether certain other statements are present. If no statement is present, SAS writes the current observation to its original place in the SAS data set. This occurs as the last action in the step as though a REPLACE statement were the last statement in the step. However, you can override this default behavior by explicitly adding the OUTPUT, REPLACE, or REMOVE statement.

You can use the automatic variable _IORC_ with the %SYSRC autocall macro to test for specific I/O error conditions that are created when you use the BY statement or the KEY= option in the MODIFY statement. The automatic variable _IORC_ contains a return code for each I/O operation that the MODIFY statement attempts to perform. The best way to test for values of _IORC_ is with the mnemonic codes that are provided by the SYSRC autocall macro.

### Placing Integrity Constraints on a Data Set

Integrity constraints are rules that you can specify in order to restrict the data values that can be stored for a variable in a SAS data file. SAS enforces integrity constraints when values associated with a variable are added, updated, or deleted. You can place integrity constraints on an existing data set using the IC CREATE statement in the DATASETS procedure.
