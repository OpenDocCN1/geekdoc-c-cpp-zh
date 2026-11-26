# Using the NODUPRECS Option

The NODUPRECS option checks for and eliminates consecutive duplicate observations. Unlike the NODUPKEY option, the NODUPRECS option compares all of the variable values for each observation to those for the previous observation that was written to the output data set. If an exact match is found, then the observation is not written to the output data set.

General form, PROC SORT with the NODUPRECS option:

```
PROC SORT DATA=SAS-data-set-name NODUPRECS;
```

where

SAS-data-set-name is a valid SAS data set name.

> Note: NODUP is an alias for NODUPRECS.

Because NODUPRECS checks only consecutive observations, some nonconsecutive duplicate observations might remain in the output data set. You can remove all duplicates with this option by sorting on all variables.

# Example

When Company.Reorder is sorted using the BY variable Product_Line and the NODUPRECS option, the duplicate observation that contains the product name Kids Children's Fleece Hat is eliminated because it exactly matches the observation that was previously written to the output data set. The duplicate observation that contains the product name Ski Jacket w/Removable Fleece is retained because it does not exactly match the observation that was previously written to the output data set.

```
proc sort data=company.reorder noduprecs;
by product_line;
run;
```

# Table 23.10 SAS Data Set Company.Reorder

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 2 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 3 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 4 | Sports | Sparkle Spray Blue | CrystalClear Optics Inc |
| 5 | Outdoors | Money Purse, Black | Top Sports |
| 6 | Sports | Mayday Serious Down Jacket | Mayday Inc |
| 7 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 8 | Clothes & Shoes | Tyfoon Linen Pants | Typhoon Clothing |