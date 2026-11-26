> The CLASS statement is easier to use than the BY statement because it does not require a sorting step. However, BY-group processing can be more efficient when your categories might contain many levels.

# Creating a Summarized Data Set Using the OUTPUT Statement

To write summary statistics to a new data set, use the OUTPUT statement in the MEANS procedure.

Syntax, OUTPUT statement:

```
OUTPUT OUT=SAS-data-set statistic=variable(s);
```

+   - OUT= specifies the name of the output data set.
+   - statistic= specifies which statistic to store in the output data set.
+   - variable(s) specifies the names of the variables to create. These variables represent the statistics for the analysis variables that are listed in the VAR statement.

Tip: You can use multiple OUTPUT statements to create several OUT= data sets.

The OUTPUT statement writes statistics to a new SAS data set. By default, the default summary statistics are produced for all numeric variables or for the variables specified in the VAR statement. To specify specific statistics to be produced in the new SAS data set, specify output-statistic-specification=variable-name in the OUTPUT statement.

The following example creates a PROC MEANS report.

```
proc means data=cert.diabetes;
   var age height weight;       /* ** 41 ** */
   class sex;                   /* ** 42 ** */
   output out=work.diabetes_by_gender   /* ** 43 ** */
      mean=AvgAge AvgHeight AvgWeight
      min=MinAge MinHeight MinWeight;
run;
proc print data=work.diabetes_by_gender noobs;   /* ** 44 ** */
   title 'Diabetes Results by Gender';
run;
```

+   1. Specify the analysis variables. The VAR statement specifies that PROC MEANS calculate the default statistics on the Age, Height, and Weight variables.
+   2. Specify subgroups for the analysis. The CLASS statement separates the analysis by the values of Sex.
+   3. Specify the output data set options. The OUTPUT statement creates the Work.Diabetes_By_Gender data set and writes the mean value to the new variables AvgAge, AvgHeight, and AvgWeight. The statement also writes the min value to the new variables, MinAge, MinHeight, and MinWeight.
+   4. Print the output data set Work.Diabetes_By_Gender. The NOBS option suppresses the observation numbers.