Formula for calculating the amount of workspace needed to sort a SAS data set:

bytes required = (key-variable-length + observation-length) * number-of-observations * 4

where key-variable-length is the length of all key variables added together. observation-length is the maximum observation length. number-of-observations is the number of observations.

Note: The multiplier 4 applies only to utility files used in releases before SAS 9 when PROC SORT needs to use disk space in order to sort the data. For in-memory sorting and sorting with SAS 9 and later, the multiplier is 2 or less.

# Example

Suppose you want to submit the following program under SAS 9:

```
proc sort data=company.customers;
   by customer_group customer_lastname;
run;
```

You can use the CONTENTS procedure or the DATASETS procedure to obtain the information that is required for the calculation.

# Figure 23.2 Partial PROC CONTENTS Output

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