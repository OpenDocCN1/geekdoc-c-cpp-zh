+   2 SAS processes the second assignment statement to create the new variable, SalePrice. The value of CostPerUnit is multiplied by 0.65, and the resulting value is added to the value of CostPerUnit to create a value for SalePrice. See Figure 7.8 below for a visual representation of how the PDV processes the second assignment statement.

# Figure 7.7 PDV: Create a New Variable, Total

| Item | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | N_ | ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | . | 1 | 0 |

# Figure 7.8 PDV: Create a New Variable, SalePrice

| Item | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | N_ | ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 | 1 | 0 |

The formats for each variable are applied before SAS adds the values to the PDV.

# End of the DATA Step

At the end of the DATA step, several actions occur. First, the values in the PDV are written to the output data set as the first observation.

```
data work.update;
set cert.invent;
Total=InStock+backord;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```

# Figure 7.9 Program Data Vector and Output Data Set

| Item | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | N_ | ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 | 1 | 0 |

| Obs | Item | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |

Next, control returns to the top of the DATA step, and the value of N_ increments from 1 to 2. Finally, the variable values in the PDV are reset to missing. Notice that the automatic variable ERROR_ is reset to 0 if necessary.

```
data work.update;
set cert.invent;
Total=InStock+backord;
SalePrice=(CostPerUnit*0.65)+CostPerUnit;
format CostPerUnit SalePrice dollar6.2;
run;
```