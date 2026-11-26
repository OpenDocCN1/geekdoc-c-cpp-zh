# WHERE= Option in PROC MEANS

This program calculates the average employee salary for two 3-way combinations of the class variables Employee_Country, Department, Employee_Gender, and Section. The WHERE= data set option in the OUTPUT statement specifies the two combinations by their _TYPE_ values. The program generates an output report and an output data set named Summary3:

```
proc means data=retail.organization;
class employee_country department
employee_gender section;
var salary;
output out=summary3 (where=(_type_ in (7,14)))
n-employees
mean-average;
run;
```

# General Recommendations

+   • To summarize data for particular combinations of class variables, use the TYPES statement in PROC MEANS.

# Additional Features

The WAYS statement in PROC MEANS provides yet another way to display summary statistics for combinations of class variables. In the WAYS statement, you specify one or more integers that define the number of class variables to combine in order to form all the unique combinations of class variables.

For example, the following program uses the WAYS statement to create summary statistics for the following combinations of the three class variables Employee_Country, Department, and Employee_Gender:

+   • each individual variable (all 1-way combinations)

+   • all 2-way combinations (Employee_Country and Department, Employee_Country and Employee_Gender, and Employee_Gender and Department).

```
proc means data=company.organization mean;
class employee_country department
employee_gender;
var salary;
ways 1 2;
output out=summary
mean=average;
run;
```

The WAYS statement can be used instead of or in addition to the TYPES statement.

Note: For more information about the WAYS statement, see the SAS documentation.