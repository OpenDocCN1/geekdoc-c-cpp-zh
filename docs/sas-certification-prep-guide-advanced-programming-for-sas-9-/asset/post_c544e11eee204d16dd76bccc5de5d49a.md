
- used with the NODUPRECS option
- followed by FIRST, processing in the DATA step
- used with the DUPOUT= option to write removed observations to a data set.

Generally, PROC SORT with the NODUPKEY option uses less I/O and CPU time than PROC SORT followed by a DATA step that uses FIRST processing. Before viewing a comparative example, examine each of the techniques that are listed above.

## Using the NODUPKEY Option

The NODUPKEY option checks for and eliminates observations that have duplicate BY-variable values. If you specify this option, then PROC SORT compares all BY-variable values for each observation to those for the previous observation that was written to the output data set. If an exact match is found, then the observation is not written to the output data set.

### General form, PROC SORT with the NODUPKEY option:

```
PROC SORT DATA=SAS-data-set-name NODUPKEY;
```

where

SAS-data-set-name is a valid SAS data set name.

## Example

The SAS data set Company.Reorder contains two duplicated observations. Observation 9 is a duplicate of observation 1, and observation 7 is a duplicate of observation 2. The duplicate observations are removed when the data is sorted by the values of Product_Line and Product_Name and when the NODUPKEY option is used.

```
proc sort data=company.reorder nodupkey;
by product_line product_name;
run;
```

## Table 23.7 SAS Data Set Company.Reorder

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 4 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 8 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 9 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |

## Table 23.8 SAS Data Set Company.Reorder, Before Removing Duplicate Observations

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 4 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 5 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 6 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 7 | Outdoors | Money Purse, Black | Top Sports |
| 8 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 9 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |

## Table 23.9 SAS Data Set Company.Reorder, Duplicate Observations Removed

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 3 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 4 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |

## Using the NODUPRECS Option

The NODUPRECS option checks for and eliminates consecutive duplicate observations. Unlike the NODUPKEY option, the NODUPRECS option compares all of the variable values for each observation to those for the previous observation that was written to the output data set. If an exact match is found, then the observation is not written to the output data set.

### General form, PROC SORT with the NODUPRECS option:

```
PROC SORT DATA=SAS-data-set-name NODUPRECS;
```

where

SAS-data-set-name is a valid SAS data set name.

> Note: NODUP is an alias for NODUPRECS.

Because NODUPRECS checks only consecutive observations, some nonconsecutive duplicate observations might remain in the output data set. You can remove all duplicates with this option by sorting on all variables.

## Example

When Company.Reorder is sorted using the BY variable Product_Line and the NODUPRECS option, the duplicate observation that contains the product name Kids Children's Fleece Hat is eliminated because it exactly matches the observation that was previously written to the output data set. The duplicate observation that contains the product name Ski Jacket w/Removable Fleece is retained because it does not exactly match the observation that was previously written to the output data set.

```
proc sort data=company.reorder noduprecs;
by product_line;
run;
```

## Table 23.10 SAS Data Set Company.Reorder

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 4 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 8 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 9 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |

## Table 23.11 SAS Data Set Company.Reorder, Before Removing Duplicate Observations

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 4 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 5 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 6 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 7 | Outdoors | Money Purse, Black | Top Sports |
| 8 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 9 | Sports | Mayday Serious Down Jacket | Mayday Inc |

## Table 23.12 SAS Data Set Company.Reorder, Duplicate Observation Remaining

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 4 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 6 | Outdoors | Money Purse, Black | Top Sports |
| 7 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 8 | Sports | Mayday Serious Down Jacket | Mayday Inc |

Both duplicate observations are removed when Company.Reorder is sorted by both Product_Line and Product_Name and when the NODUPRECS option is used.

```
proc sort data=company.reorder noduprecs;
by product_line product_name;
run;
```

## Table 23.13 SAS Data Set Company.Reorder, Both Duplicate Observations Removed

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 3 | Clothes & Shoes | Typhoon Linen Pants | Typhoon Clothing |
| 4 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |

Note: The SORTDUP= system option controls how NODUPRECS processing works. Specifying SORTDUP=PHYSICAL removes duplicates based on all variables in the data set. This is the default. Specifying SORTDUP=LOGICAL removes duplicates based only on the variables that remain after the DROP= and KEEP= data set options are processed. See the SAS documentation for more information.

## Using the EQUALS | NOEQUALS Option

EQUALS | NOEQUALS is a SORT procedure option that helps to determine the order of observations in the output data set. When you use NODUPRECS or NODUPKEY to remove observations from the output data set, the choice of EQUALS or NOEQUALS can have an effect on which observations are removed.

EQUALS is the default. For observations that have identical BY-variable values, EQUALS maintains the order from the input data set in the output data set. NOEQUALS does not necessarily preserve this order in the output data set. NOEQUALS can save CPU time and memory resources.

## Example

The following program uses PROC SORT with the NODUPKEY option and the NOEQUALS option to create an output data set that contains only the first observation in each BY group. Notice that the output data set Work.New contains different observations when the EQUALS option is used.

```
proc sort data=company.products out=work.new
   nodupkey noequals;
   by product_line;
run;
