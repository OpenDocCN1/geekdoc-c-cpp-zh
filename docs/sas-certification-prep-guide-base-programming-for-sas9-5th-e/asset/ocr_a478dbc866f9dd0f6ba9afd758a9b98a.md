are overwritten by values of the same-named variable in subsequent observations. SAS writes the combined observation to the new data set and retains the values in the PDV until the BY value changes in all the data sets.

```
data work.claims;
merge cert.clients
cert.amounts;
by name;
run;
```

![](bbox=[0.46, 0.14, 0.67, 0.21])

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |

+   If the BY values do not match, SAS determines which BY value comes first and reads the observation that contains this value into the PDV. Then the contents of the PDV are written.

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 15OCT16 | 43 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |