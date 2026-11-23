| Obs | Origin | Type | VarName | Quantile | Estimate |
|---|---|---|---|---|---|
| 1 | Asia | SUV | MPG_City | 100% Max | 22.0 |
| 2 | Asia | SUV | MPG_City | 99% | 22.0 |
| 3 | Asia | SUV | MPG_City | 95% | 22.0 |
| 4 | Asia | SUV | MPG_City | 90% | 21.0 |
| 5 | Asia | SUV | MPG_City | 75% Q3 | 19.0 |
| 6 | Asia | SUV | MPG_City | 50% Median | 17.0 |
| 7 | Asia | SUV | MPG_City | 25% Q1 | 15.0 |
| 8 | Asia | SUV | MPG_City | 10% | 13.0 |
| 9 | Asia | SUV | MPG_City | 5% | 13.0 |
| 10 | Asia | SUV | MPG_City | 1% | 13.0 |
| 11 | Asia | SUV | MPG_City | 0% Min | 13.0 |

Program 8.5 reshapes and sorts the data so that the variables can be compared by country. The program renames type to vehicle_type in order to make the variable names more specific.

# Program 8.5: Reshaping the Data

```
data medians;
   length mileage_type $8; /* to avoid truncation */
   set q;
   where quantile='50% Median';
   mileage_Type=substr(varname,5); /* remove MPG_ */
   drop varname;
   rename type=vehicle_type; /* to clarify variable names */
run;

proc sort data=medians;
   by mileage_type vehicle_type origin;
run;
```

The medians data set is shown in Output 8.5.

# Output 8.5: The Reshaped Data