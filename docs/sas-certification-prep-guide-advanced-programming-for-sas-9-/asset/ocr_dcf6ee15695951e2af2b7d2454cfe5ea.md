| Value | Label |
| :--- | :--- |
| YYC | Calgary, AB |
| YYZ | Toronto, ON |
| YQB | Quebec, QC |
| YUL | Montreal, QC |

# Step 1: Create a SAS Data Set from the Format

First, you write the SAIRPORT. format out as a SAS data set. In the code below, the output data set is named Sasuser.Fmtdata. The SELECT statement is used so that the resulting data set has only the data for the SAIRPORT. format. Without the SELECT statement, the data would have values for all the formats in the Sasuser.Formats catalog.

```
proc format lib=sasuser cntlout=sasuser.fmtdata;
   select $airport;
run;
```

When you use the CNTLOUT= option, SAS creates an output data set that has many variables for storing information about the format. The output data set Sasuser.Fmtdata has 50 rows and 21 columns. In the PRINT procedure below, the VAR statement specifies only a few of the variables to print:

```
proc print data=sasuser.fmtdata (obs=5) noobs;
   var fmtname start end label min max
      default length fuzz;
run;
```

| FMTNAME | START | END | LABEL | MIN | MAX | DEFAULT | LENGTH | FUZZ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AIRPORT | AKL | AKL | Auckland | 1 | 40 | 22 | 22 | 0 |
| AIRPORT | AMS | AMS | Amsterdam | 1 | 40 | 22 | 22 | 0 |
| AIRPORT | ANC | ANC | Anchorage, AK | 1 | 40 | 22 | 22 | 0 |
| AIRPORT | ARN | ARN | Stockholm | 1 | 40 | 22 | 22 | 0 |
| AIRPORT | ATH | ATH | Athens (Aihinai) | 1 | 40 | 22 | 22 | 0 |

As you can see, the data set contains End and other variables that were not in the original data. When you use the CNTLIN= option, if there is no End variable in the data set, SAS assumes that the Start and End variables have the same value. When you write the format out as a data set using the CNTLOUT= option, both variables are in the data set.

# Step 2: Edit the Data Set

The next step in updating the format is to edit the data set. You could use PROC SQL or a DATA step to add lines to the data set, or you could add rows using VIEWTABLE. Whatever method you choose, you must add values for the FmtName, Start, End, and Label variables. If the values for Start and End are the same, you must enter values for both variables or SAS will return an error. You do not have to add values for the other variables in the data set.