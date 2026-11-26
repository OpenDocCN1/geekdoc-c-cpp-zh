+   1. TYPES Statement in PROC MEANS
+   2. NWAY Option in Two PROC MEANS Steps
+   3. WHERE= Option in PROC MEANS

The following programs show each of these techniques. You can use these samples as models for creating benchmark programs in your own environment. Your results might vary depending on the structure of your data, your operating environment, and the resources that are available at your site. You can also view general recommendations for summarizing data for combinations of class variables.

# Programming Techniques

# TYPES Statement in PROC MEANS

This program calculates the average employee salary for two 3-way combinations of the class variables Employee_Country, Department, Employee_Gender, and Section. The TYPES statement specifies the two combinations. The program generates an output report and an output data set named Summary.

```
proc means data-retail.organization mean;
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

# NWAY Option in Two PROC MEANS Steps

Each of the two PROC MEANS steps in this program calculates the average employee salary for a combination of three of the four class variables Employee_Country, Department, Employee_Gender, and Section. In each step, the NWAY option specifies that all three variables that are specified in the CLASS statement should be combined. The program generates an output report and two output data sets named Summary1 and Summary2.

```
proc means data-retail.organization nway;
 class employee_country department
 employee_gender;
 var salary;
 output out=summary1
 n=employees
 mean=average;
run;
```

```
proc means data-retail.organization nway;
 class department section
 employee_gender;
 var salary;
 output out=summary2
 n=employees
 mean=average;
run;
```