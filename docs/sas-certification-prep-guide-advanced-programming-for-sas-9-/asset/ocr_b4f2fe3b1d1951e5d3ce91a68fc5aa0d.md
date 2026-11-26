| Obs | FlightID | RouteID | Origin | Dest | CapCargo | Date | CargoWgt | CargoRev |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | IA00100 | 0000001 | RDU | LHR | 82400 | 01JAN1999 | 45600 | $111,720.00 |
| 2 | IA00100 | 0000001 | RDU | LHR | 82400 | 01AUG1999 | 46600 | $109,270.00 |
| 3 | IA00100 | 0000001 | RDU | LHR | 82400 | 20AUG1999 | 44600 | $109,270.00 |
| 4 | IA00100 | 0000001 | RDU | LHR | 82400 | 02SEP1999 | 47400 | $116,130.00 |
| 5 | IA00100 | 0000001 | RDU | LHR | 82400 | 29DEC1999 | 44200 | $108,290.00 |

The output below shows the first five observations of the SAS data set Cargo99 after it was modified by Newcgum. Notice that the three variables in the first observation were updated by the values in Newcgum.

| Obs | FlightID | RouteID | Origin | Dest | CapCargo | Date | CargoWgt | CargoRev |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | IA00100 | 0000001 | RDU | LHR | 35055 | 01JAN1999 | . | $121,879.98 |
| 2 | IA00100 | 0000001 | RDU | LHR | 82400 | 01AUG1999 | 46600 | $109,270.00 |
| 3 | IA00100 | 0000001 | RDU | LHR | 82400 | 20AUG1999 | 44600 | $109,270.00 |
| 4 | IA00100 | 0000001 | RDU | LHR | 82400 | 02SEP1999 | 47400 | $116,130.00 |
| 5 | IA00100 | 0000001 | RDU | LHR | 82400 | 29DEC1999 | 44200 | $108,290.00 |

# Handling Duplicate Values

When you use an index to locate values to update, duplicate values of the indexed variable in the transaction data set might cause problems. We consider what happens with various scenarios when you use the following code to update the master data set M with values from the transaction data set T. The index on the M data set is built on the variable A:

```
data m;
   set t (rename=(b=newb));
   modify m key=a;
   b=newb;
run;
```

If there are duplications in the master data set, only the first occurrence is updated.

![](bbox=[0.215, 0.685, 0.52, 0.775])

If you want all duplicates in the master data set to be updated with the transaction value, use a DO loop to execute a SET statement with the KEY= option multiple times.

If there are nonconsecutive duplications in the transaction data set, SAS updates the first observation in the master data set. The last duplicate transaction value is the result in the master data set after the update.