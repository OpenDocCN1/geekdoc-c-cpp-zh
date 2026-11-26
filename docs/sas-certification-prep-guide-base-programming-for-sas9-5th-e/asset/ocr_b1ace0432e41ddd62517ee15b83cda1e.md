# Figure 7.10 Program Data Vector and Output Data Set

| Item | IDNum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| Bird Feeder | LG088 | 3 | 20 | $5.00 | . | . | 2 | 0 |

| Obs | Item | IDNum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | Bird Feeder | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |

# Iterations of the DATA Step

You can see that the DATA step works like a loop, repetitively executing statements to read data values and create observations one by one. At the beginning of the second iteration, the value of _N_ is 2, and _ERROR_ is still 0. Each loop (or cycle of execution) is called an iteration.

# Figure 7.11 Iterations of the DATA Step

```
data work.update;
   set cert.invent;
   Total=InStock+backord;
   SalePrice=(CostPerUnit*0.65)+CostPerUnit;
   format CostPerUnit SalePrice dollar6.2;
run;
```

As the SET statement executes for the second time, the values from the second record are read from the input table into the PDV.

# Figure 7.12 Program Data Vector and Output Data Set

| Item | IDNum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| 6 Glass Mugs | SB082 | 6 | 12 | $1.50 | . | . | 2 | 0 |

| Obs | Item | IDNum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 2 | 6 Glass Mugs | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

Next, the value for Total is calculated based on the current values for InStock and BackOrd.

```
data work.update;
   set cert.invent;
   Total=InStock+backord;
   SalePrice=(CostPerUnit*0.65)+CostPerUnit;
   format CostPerUnit SalePrice dollar6.2;
run;
```