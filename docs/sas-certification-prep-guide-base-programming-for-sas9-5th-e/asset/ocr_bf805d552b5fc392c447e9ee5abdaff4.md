# Output 4.6 PROC PRINT Output of Work.Class

| Obs | Name | Gender | Age |
|---|---|---|---|
| 1 | Louise | F | 12 |
| 2 | James | M | 12 |
| 3 | John | M | 12 |
| 4 | Robert | M | 12 |
| 5 | Alice | F | 13 |
| 6 | Barbara | F | 13 |
| 7 | Jeffery | M | 13 |
| 8 | Carol | F | 14 |
| 9 | Judy | F | 14 |
| 10 | Alfred | M | 14 |
| 11 | Henry | M | 14 |
| 12 | Janet | F | 15 |
| 13 | Mary | F | 15 |
| 14 | Ronald | M | 15 |
| 15 | William | M | 15 |
| 16 | Philip | M | 16 |

# Reading and Verifying Data

# Verifying the Code That Reads the Data

Before you read a complete external file, you can verify the code that reads the data by limiting the number of observations that SAS reads. You can use the OPTIONS statement with the OBS= option before the IMPORT procedure to limit the number of observations that SAS reads from your external file.

The program below reads the first five records in the external data file that is referenced by PROC IMPORT.

```
options obs=5;
proc import datafile="C:\Users\Student1\cert\boot.csv"
    dbms=csv
    out=shoes
    replace;
    getnames=no;
run;
```

# Checking DATA Step Processing

After PROC IMPORT runs the DATA step to read the data, messages in the log verify that the data was read correctly. The notes in the log indicate the following: