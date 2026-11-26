| Obs | FlightID | RouteID | Origin | Dest | Cap1st | CapBusiness | CapEcon |
|---|---|---|---|---|---|---|---|
| 1 | IA00100 | 0000101 | RDU | LHR | 14 | 30 | 163 |
| 2 | IA00201 | 0000002 | LHR | RDU | 14 | 30 | 163 |
| 3 | IA00300 | 0000003 | RDU | FRA | 14 | 30 | 163 |
| 4 | IA00400 | 0000400 | FRA | RDU | 14 | 30 | 163 |
| 5 | IA00500 | 0000035 | RDU | JFK | 16 | | 251 |

# Handling Duplicate Values

When you use the MODIFY and BY statements to update a data set, WHERE processing starts at the top of the master data set and finds the first match and updates it. We will consider what happens if there are duplicate values in the master or transaction data sets.

Suppose you have the following code to make updates to the master data set M using the transaction data set T:

```
data m;
modify m t;
by a;
run;
```

If duplicate values of the BY variable exist in the master data set, only the first observation in the group of duplicate values is updated because WHERE processing begins at the top of the data set and updates the first match.

![](bbox=[0.27, 0.52, 0.59, 0.63])

If duplicate values of the BY variable exist in the transaction data set, the duplicate values overwrite each other so that the last value in the group of duplicate transaction values is the result in the master data set.

![](bbox=[0.27, 0.71, 0.59, 0.82])

You can avoid overwriting duplicate values by writing an accumulation statement so that all the observations in the transaction data set are added to the master observation.

If duplicate values exist in both the master and transaction data sets, you can use PROC SQL to apply the duplicate values in the transaction data set to the duplicate values in the master data set in a one-to-one correspondence.