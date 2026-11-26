# Avoiding Unnecessary Sorts

# Overview

In some cases you can avoid a sort by using

+   • BY-group processing with an index

+   • BY-group processing with the NOTSORTED option

+   • a CLASS statement

+   • the SORTEDBY= data set option.

# Using BY-Group Processing with an Index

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

+   • It is generally less efficient than sequentially reading a sorted data set because processing BY groups typically means retrieving the entire file.

+   • It requires storage space for the index.

Note: A BY statement does not use an index if the BY statement includes the DESCENDING or NOTSORTED option or if SAS detects that the data file is physically stored in sorted order on the BY variables.

Note: If you use a MODIFY statement, the data does not need to be ordered. However, your program might run more efficiently with ordered data.