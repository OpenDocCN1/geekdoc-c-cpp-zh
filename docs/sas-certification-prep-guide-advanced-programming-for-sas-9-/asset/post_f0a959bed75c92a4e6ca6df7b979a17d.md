
## General form, WHERE= data set option in a basic OUTPUT statement

```
OUTPUT <OUT=SAS-data-set> <output-statistic-specification(s)> (WHERE= (where-expression-1 <logical-operator where-expression-n>));
```

where

SAS-data-set specifies the new output data set as a 1-level or 2-level name.

output-statistic-specification(s) specifies the statistic(s) to store in the output data set and names one or more variables that contain the statistics.

where-expression is an arithmetic or logical expression that consists of a sequence of operators, operands, and SAS functions. An operand is a variable, a SAS function, or a constant. An operator is a symbol that requests a comparison, logical operation, or arithmetic calculation. The expression must be enclosed in parentheses.

logical-operator can be AND, AND NOT, OR, or OR NOT.

When you use the WHERE= option in the OUTPUT statement, SAS must calculate all possible combinations of class variables, and subsetting does not occur until the results are written to output.

## Example: Using the WHERE= Option in PROC MEANS

Suppose you want to calculate average employee salaries and to group results for two 2-way combinations of the three class variables Employee_Country, Department, and Employee_Gender. All possible combinations of these variables are listed below:

| _TYPE_ Value | Variables Combined | Dimension |
| --- | --- | --- |
| 1 | Employee_Gender | 1-way |
| 2 | Department | 1-way |
| 3 | Department * Employee_Gender | 2-way |
| 4 | Employee_Country | 1-way |
| 5 | Employee_Country * Employee_Gender | 2-way |
| 6 | Employee_Country * Department | 2-way |
| 7 | Employee_Country * Department * Employee_Gender | 3-way |

To specify the types by _TYPE_ value, you can use the WHERE= option in the OUTPUT statement as shown below:

```
proc means data=company.organization_dim;
class employee_country department
employee_gender;
var salary;
output out=summary
(where=(_type_ in (5,6))) n=employees mean=average; run;
```

A partial view of the output report is shown below:

| Employee Country | Department | Employee Gender | N Obs | N | Mean | Std Dev | Minimum | Maximum |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Australia | Administration | Female | 8 | 8 | 30334.38 | 6078.40 | 25695.00 | 46228.00 |
| | | Male | 5 | 5 | 27344.00 | 1216.34 | 26500.00 | 29250.00 |
| | Engineering | Female | 1 | 1 | 27645.00 | . | 27645.00 | 27645.00 |
| | | Male | 3 | 3 | 30005.00 | 1903.05 | 28000.00 | 31670.00 |
| | Sales | Female | 36 | 36 | 27191.53 | 1831.47 | 24015.00 | 30890.00 |
| | | Male | 42 | 42 | 27607.98 | 2344.65 | 24100.00 | 36005.00 |
| | Sales Management | Male | 3 | 3 | 119756.67 | 30831.75 | 87975.00 | 163040.00 |
| | Stock & Shipping | Female | 3 | 3 | 30975.00 | 4441.63 | 27365.00 | 35925.00 |
| | | Male | 7 | 7 | 35755.00 | 13816.32 | 26190.00 | 60680.00 |
| Belgium | Administration | Female | 6 | 6 | 28007.50 | 1797.21 | 26195.00 | 30658.00 |
| | | Male | 5 | 5 | 31725.00 | . | 31645.00 | 43280.00 |

A partial view of the output data set Work.Summary is shown below:

| Obs | Employee_Country | Department | Employee_Gender | _TYPE_ | _FREQ_ | employees | average |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Australia | | Female | 5 | 40 | 40 | $27,961 |
| 2 | Australia | | Male | 5 | 60 | 60 | $33,359 |
| 3 | Belgium | | Female | 5 | 27 | 27 | $30,342 |
| 4 | Belgium | | Male | 5 | 33 | 33 | $29,754 |
| 5 | Germany | | Female | 5 | 45 | 45 | $34,000 |
| 6 | Germany | | Male | 5 | 53 | 53 | $27,262 |
| 7 | Denmark | | Female | 5 | 23 | 23 | $27,857 |
| 8 | Denmark | | Male | 5 | 20 | 20 | $34,464 |
| 9 | Spain | | Female | 5 | 29 | 29 | $26,363 |
| 10 | Spain | | Male | 5 | 27 | 27 | $29,323 |

Next, compare the resources that are used by these summarization techniques:

- the TYPES statement in PROC MEANS
- the NWAY option in multiple PROC MEANS steps
- the WHERE= option in PROC MEANS.

## Comparative Example: Displaying Summary Statistics for Combinations of Class Variables

### Overview

Suppose you want to summarize the data set Retail.Organization by calculating average employee salaries for two 3-way combinations of four class variables:

- Employee_Country, Department, and Employee_Gender
- Department, Section, and Employee_Gender.

You can use the following techniques to produce an output report and one or more output data sets:

1. TYPES Statement in PROC MEANS
2. NWAY Option in Two PROC MEANS Steps
3. WHERE= Option in PROC MEANS

The following programs show each of these techniques. You can use these samples as models for creating benchmark programs in your own environment. Your results might vary depending on the structure of your data, your operating environment, and the resources that are available at your site. You can also view general recommendations for summarizing data for combinations of class variables.

### Programming Techniques

### TYPES Statement in PROC MEANS

This program calculates the average employee salary for two 3-way combinations of the class variables Employee_Country, Department, Employee_Gender, and Section. The TYPES statement specifies the two combinations. The program generates an output report and an output data set named Summary.

```
proc means data=retail.organization mean;
class employee_country department
employee_gender section;
var salary;
types employee_country*department*employee_gender
department*section*employee_gender;
output out=summary
n=employees
mean=average;
run;
```

### NWAY Option in Two PROC MEANS Steps

Each of the two PROC MEANS steps in this program calculates the average employee salary for a combination of three of the four class variables Employee_Country, Department, Employee_Gender, and Section. In each step, the NWAY option specifies that all three variables that are specified in the CLASS statement should be combined. The program generates an output report and two output data sets named Summary1 and Summary2.

```
proc means data=retail.organization nway;
class employee_country department
employee_gender;
var salary;
output out=summary1
n=employees
mean=average;
run;
```

```
proc means data=retail.organization nway;
class department section
employee_gender;
var salary;
output out=summary2
n=employees
mean=average;
run;
```

### WHERE= Option in PROC MEANS

This program calculates the average employee salary for two 3-way combinations of the class variables Employee_Country, Department, Employee_Gender, and Section. The WHERE= data set option in the OUTPUT statement specifies the two combinations by their _TYPE_ values. The program generates an output report and an output data set named Summary3:

```
proc means data=retail.organization;
class employee_country department
employee_gender section;
var salary;
output out=summary3 (where=(_type_ in (7,14)))
n=employees
mean=average;
run;
```

### General Recommendations

- To summarize data for particular combinations of class variables, use the TYPES statement in PROC MEANS.

### Additional Features

The WAYS statement in PROC MEANS provides yet another way to display summary statistics for combinations of class variables. In the WAYS statement, you specify one or more integers that define the number of class variables to combine in order to form all the unique combinations of class variables.

For example, the following program uses the WAYS statement to create summary statistics for the following combinations of the three class variables Employee_Country, Department, and Employee_Gender:

- each individual variable (all 1-way combinations)
- all 2-way combinations (Employee_Country and Department, Employee_Country and Employee_Gender, and Employee_Gender and Department).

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
