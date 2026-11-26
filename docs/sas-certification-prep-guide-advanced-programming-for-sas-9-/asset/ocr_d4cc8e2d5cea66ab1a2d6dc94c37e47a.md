# Table 23.13 SAS Data Set Company.Reorder, Both Duplicate Observations Removed

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 3 | Clothes \& Shoes | Tyfoon Linen Pants | Typhoon Clothing |
| 4 | Clothes \& Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Sports | Sparkle Spray Blue CrystalClear | Optics Inc |

Note: The SORTDUP= system option controls how NODUPRECS processing works. Specifying SORTDUP=PHYSICAL removes duplicates based on all variables in the data set. This is the default. Specifying SORTDUP=LOGICAL removes duplicates based only on the variables that remain after the DROP= and KEEP= data set options are processed. See the SAS documentation for more information.

# Using the EQUALS | NOEQUALS Option

EQUALS | NOEQUALS is a SORT procedure option that helps to determine the order of observations in the output data set. When you use NODUPRECS or NODUPKEY to remove observations from the output data set, the choice of EQUALS or NOEQUALS can have an effect on which observations are removed.

EQUALS is the default. For observations that have identical BY-variable values, EQUALS maintains the order from the input data set in the output data set. NOEQUALS does not necessarily preserve this order in the output data set. NOEQUALS can save CPU time and memory resources.

# Example

The following program uses PROC SORT with the NODUPKEY option and the NOEQUALS option to create an output data set that contains only the first observation in each BY group. Notice that the output data set Work.New contains different observations when the EQUALS option is used.

```
proc sort data=company.products out=work.new
   nodupkey noequals;
   by product_line;
run;
```