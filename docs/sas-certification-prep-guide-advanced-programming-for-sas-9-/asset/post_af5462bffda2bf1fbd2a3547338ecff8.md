
| Combinations of Class Variables | Technique | Example |
| :--- | :--- | :--- |
| specific combinations: a * b and a * c | TYPES statement in PROC MEANS | proc means data=lib.dataset mean;<br>class a b c;<br>var salary;<br>types a*b a*c;<br>output out=summary2<br>mean=average;<br>run; |
| specific combinations: a * b and a * c | NWAY option in multiple PROC MEANS steps | proc means data=lib.dataset nway;<br>class a b;<br>var salary;<br>output out=summary3a<br>mean=average;<br>run;<br><br>proc means data=lib.dataset nway;<br>class a c;<br>var salary;<br>output out=summary3b<br>mean=average;<br>run; |
| specific combinations: a * b and a * c | WHERE= option in the OUTPUT statement in PROC MEANS | proc means data=lib.dataset;<br>class a b c;<br>var salary;<br>output out=summary4<br>(where=(_type_ in (5,3)))<br>nemployees<br>mean=average;<br>run; |

## Comparing Resource Usage across Three Techniques for Using PROC MEANS

The three techniques for summarizing data for specific combinations of class variables (all but the basic PROC MEANS step) differ in resource usage as follows:

- The TYPES statement in a PROC MEANS step uses the fewest resources.
- A program that contains the NWAY option in multiple PROC MEANS steps uses the most resources because SAS must read the data set separately for each PROC MEANS step.
- The WHERE= data set option in a PROC MEANS step uses more resources than the TYPES statement in PROC MEANS because SAS must calculate all possible combinations of class variables before subsetting. However, the WHERE= data set option in PROC MEANS uses fewer resources than the NWAY option in multiple PROC MEANS steps.

We will learn how to use a basic PROC MEANS step and the three other techniques that are listed above.

## Using a Basic PROC MEANS Step to Combine All Class Variables

By default, PROC MEANS (or PROC SUMMARY) creates the following:

- an output report that groups data and displays summary statistics for the combination of all the class variables
- an output data set that groups data and displays summary statistics for all possible combinations of the n class variables (from 1-way to n-way), as well as for the entire data set.

### Example: Displaying Summary Statistics for All Combinations of the Class Variables

Suppose you want to calculate average employee salaries and to group results for the combination of the three class variables Employee_Country, Department, and Employee_Gender.

The following PROC MEANS program creates both a report and a SAS data set:

```
proc means data=company.organization_dim mean;
   class employee_country department
      employee_gender;
   var salary;
   output out=summary mean=average;
run;
```

The report groups data and displays summary statistics for the combination of the three class variables. A partial view of the output report is shown below:

| Employee_Country | Department | Employee_Gender | N Obs | Mean |
|---|---|---|---|---|
| Australia | Administration | Female | 8 | 30334.38 |
| | | Male | 5 | 27644.00 |
| | Engineering | Female | 1 | 27645.00 |
| | | Male | 3 | 30005.00 |
| | Sales | Female | 36 | 27191.53 |
| | | Male | 42 | 27807.98 |
| | Sales Management | Male | 3 | 119756.67 |
| | Stock & Shipping | Female | 3 | 30975.00 |
| | | Male | 7 | 35755.00 |
| Belgium | Administration | Female | 6 | 28007.50 |
| | | Male | 5 | 31235.00 |

The output data set groups data and displays summary statistics for both of the following:

- all possible combinations (1-way, 2-way, and 3-way) of the three class variables:
  - Employee_Gender
  - Department
  - Department and Employee_Gender
  - Employee_Country
  - Employee_Country and Employee_Gender
  - Employee_Country and Department
  - Employee_Country and Department and Employee_Gender
- the entire data set.

A partial view of the output data set is shown below:

| Obs | Employee_Country | Department | Employee_Gender | _TYPE_ | _FREQ_ | average |
|---|---|---|---|---|---|---|
| 1 | | | | 0 | 1049 | $33,807 |
| 2 | | | Female | 1 | 479 | $32,511 |
| 3 | | | Male | 1 | 575 | $34,791 |
| 4 | | Accounts | | 2 | 17 | $40,026 |
| 5 | | Accounts Management | | 2 | 9 | $44,131 |
| 6 | | Administration | | 2 | 121 | $30,367 |
| 7 | | Concession Management | | 2 | 11 | $33,839 |
| 8 | | Engineering | | 2 | 31 | $29,615 |
| 9 | | Executives | | 2 | 4 | $286,333 |
| 10 | | Group Financials | | 2 | 3 | $44,032 |

### Understanding Types

Each combination of class variables that is used to calculate and group statistics for PROC MEANS is called a type.

For example, the following basic PROC MEANS step specifies the three class variables a, b, and c:

```
proc means data=lib.dataset mean;
class a b c;
var salary;
output out=summary1
mean=average;
run;
```

This PROC MEANS step generates seven possible types (combinations of the three variables):

| Variables Combined | Dimension |
|---|---|
| c | 1-way |
| b | 1-way |
| b * c | 2-way |
| a | 1-way |
| a * c | 2-way |
| a * b | 2-way |
| a * b * c | 3-way |

SAS uses the _TYPE_ variable to specify the combination of class variables that PROC MEANS uses to calculate the statistics for each observation in the output data set. The _TYPE_ variable has a unique value for each combination. SAS always combines the class variables in a particular sequence, based on the order in which they are listed in the CLASS statement, in order to assign the _TYPE_ values. For example, for each of the seven types (seven possible combinations of three class variables) shown above, SAS assigns a value to _TYPE_ as follows:

| _TYPE_ Value | Description of Combination | Variables Combined | Dimension |
|---|---|---|---|
| 1 | rightmost variable only | c | 1-way |
| 2 | middle variable only | b | 1-way |
| 3 | rightmost variable and middle variable | b * c | 2-way |
| 4 | leftmost variable | a | 1-way |
| 5 | leftmost variable and rightmost variable | a * c | 2-way |
| 6 | leftmost variable and middle variable | a * b | 2-way |
| 7 | rightmost variable and middle variable and leftmost variable | a * b * c | 3-way |

As the number of class variables increases, so does the number of types. However, the highest _TYPE_ value (7, in this example) always indicates the combination of all class variables.

SAS includes the _TYPE_ variable in the output data set that is generated by PROC MEANS. In the output from the basic PROC MEANS step that was shown in the previous section, you can see that the observations are listed in order of increasing values of the _TYPE_ variable:

| Obs | Employee_Country | Department | Employee_Gender | _TYPE_ | _FREQ_ | average |
|---|---|---|---|---|---|---|
| 1 | | | | 0 | 1048 | $33,807 |
| 2 | | | Female | 1 | 472 | $32,611 |
| 3 | | | Male | 1 | 575 | $34,791 |
| 4 | | Accounts | | 2 | 17 | $40,026 |
| 5 | | Accounts Management | | 2 | 9 | $44,131 |
| 6 | | Administration | | 2 | 121 | $30,367 |
| 7 | | Consulting Management | | 2 | 11 | $38,399 |
| 8 | | Engineering | | 2 | 31 | $29,815 |
| 9 | | Executives | | 2 | 4 | $286,333 |
| 10 | | Group Financials | | 2 | 3 | $44,022 |

The first observation in the output data set has a _TYPE_ value of 0, which indicates that the statistics are generated for the entire data set.

Note: SAS calculates the _TYPE_ variable even if no output data set is requested.

By default, the output data set that is generated by PROC MEANS contains a separate observation for each unique combination of values of the class variables for each type. Each unique combination of values within a type is called a level of that type. In the output data set linked above (for example, there are 17 levels for type 2, 17 observations that have a _TYPE_ value of 2).

The output report that is generated by the basic PROC MEANS step contains only the observations that represent a combination of all of the class variables (the observations for which _TYPE_ =7). The _TYPE_ variable is not displayed in the report.

## Using the TYPES Statement in PROC MEANS to Combine Class Variables

You can use the TYPES statement in PROC MEANS to specify which combinations of the class variables are used for grouping data and for calculating statistics. The CLASS statement is required in order to use the TYPES statement.
