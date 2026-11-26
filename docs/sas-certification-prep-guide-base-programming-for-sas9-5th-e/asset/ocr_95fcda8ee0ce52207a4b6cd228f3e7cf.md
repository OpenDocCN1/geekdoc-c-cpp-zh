| Option | Description |
| :--- | :--- |
| `<ORDER=DATA | FORMATTED | FREQ | INTERNAL>=` | Specifies the order of the variable levels in the frequency and crosstabulation tables, which you request in the TABLES statement.
The ORDER= option can take the following values:
DATA
order of appearance in the input data set
FORMATTED
external formatted value, except for numeric variables with no explicit format, which are sorted by their unformatted (internal) value
FREQ
descending frequency count; levels with the most observations come first in the order
INTERNAL
unformatted value
Note: The ORDER= option does not apply to missing values, which are always ordered first. |
| PAGE | Displays only one table per page. Otherwise, PROC FREQ displays multiple tables per page as space permits.
Note: The PAGE option is not valid with the COMPRESS option. |

# Example: Creating a One-Way Frequency Table (Default)

By default, the FREQ procedure creates a one-way table that contains the frequency, percent, cumulative frequency, and cumulative percent of every value of every variable in the input data set. In the following example, the FREQ procedure creates crosstabulation tables for each of the variables.

```
proc freq data=cert.usa;
run;
```

# Output 15.9 PROC FREQ Output of Cert.Usa

| Dept | Frequency | Percent | Cumulative Frequency | Cumulative Percent |
| :--- | :--- | :--- | :--- | :--- |
| ADM10 | 5 | 33.33 | 5 | 33.33 |
| ADM20 | 4 | 26.67 | 9 | 60.00 |
| ADM30 | 2 | 13.33 | 11 | 73.33 |
| CAM10 | 3 | 20.00 | 14 | 93.33 |
| CAM20 | 1 | 6.67 | 15 | 100.00 |