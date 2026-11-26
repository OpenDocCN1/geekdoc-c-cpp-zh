

If any of these statements appear in sequence in the PROC step, the sequence forms a RUN group. For example, if a REPAIR statement appears immediately after a SAVE statement, the REPAIR statement does not force the SAVE statement to execute; it becomes part of the same RUN group. To execute the RUN group, submit one of the following statements:

- PROC DATASETS
- MODIFY
- APPEND
- QUIT
- CONTENTS
- RUN
- COPY
- another DATA or PROC step.

## Comparative Example: Modifying the Descriptor Portion of SAS Data Sets

## Overview

Suppose you want to use the DATASETS procedure to modify the data sets NewCustomer, NewOrders, and NewItems.

Techniques for accomplishing this task include using

- 1. Multiple DATASETS Procedures
- 2. A Single DATASETS Procedure.

The following sample programs show each of these techniques. You can use these samples as models for creating benchmark programs in your own environment. Your results might vary depending on the structure of your data, your operating environment, and the resources that are available at your site. You can also view general recommendations for avoiding unnecessary procedure invocation.

## Programming Techniques

## Multiple DATASETS Procedures

This program invokes PROC DATASETS three times to modify the descriptor portion of the data set NewCustomer, two times to modify the descriptor portion of the data set NewOrders, and once to change the name of the data set NewItems.

```
proc datasets lib=company nolist;
   modify newcustomer;
   rename Country_ID=Country_Name
      Name=Customer_Name;
quit;
```

```
proc datasets lib=company nolist;
   modify newcustomer;
   format birth_date date9.;
quit;
```

```
proc datasets lib=company nolist;
   modify newcustomer;
   label birth_date='Date of Birth';
quit;
```

```
proc datasets lib=company nolist;
   modify neworders;
   rename Order_ID
      employee=Employee_ID
      customer=Customer_ID;
quit;
```

```
proc datasets lib=company nolist;
   modify neworders;
   format order_date date9.;
quit;
```

```
proc datasets lib=company nolist;
   change newitems=NewOrder_Items;
quit;
```

## Single DATASETS Procedure

This program invokes PROC DATASETS once to modify the descriptor portion of the data sets NewCustomer and NewOrders, and to change the name of the data set NewItems. This technique is more efficient.

```
proc datasets lib=company nolist;
   modify newcustomer;
      rename ID=Country
         country=Customer_Name;
   format birth_date date9.;
   label birth_date='Date of Birth';
   modify neworders;
      rename Order_ID=Employee_ID
         employee=Customer_ID
         customer=Customer_ID;
   format order_date date9.;
   change newitems=NewOrder_Items;
quit;
```

## General Recommendations

- Invoke the DATASETS procedure once and process all the changes for a library in one step to save CPU and I/O resources—at the cost of memory resources.

- Use the NOLIST option on the PROC DATASETS statement. The NOLIST option suppresses printing of the library members in the log. Using NOLIST can save I/O.

Note: Because the specified library could change between invocations of the DATASETS procedure, the procedure is reloaded into memory for each invocation.

## Summary

## Executing Only Necessary Statements

You minimize the CPU time that SAS uses when you execute the minimum number of statements in the most efficient order.

For a more efficient program, place the subsetting IF statement as soon as logically possible in a DATA step when creating a subset of data.

Review guidelines for using conditional logic efficiently with IF-THEN/ELSE statements or SELECT statements. Remember to minimize the number of statements that use SAS functions or arithmetic operators.

Conditionally execute only necessary statements by placing statements in groups that are associated with IF-THEN/ELSE statements or SELECT/WHEN statements. Groups of statements execute only when a particular condition is true. Review the criteria for using DO groups efficiently.

Review the related comparative examples:

- “Comparative Example: Creating a Subset of Data” on page 768
- “Comparative Example: Creating Variables Conditionally Using DO Groups” on page 771
- “Comparative Example: Creating Variables Conditionally When Calling Functions” on page 773
- “Comparative Example: Creating Data in DO Groups” on page 778

## Eliminating Unnecessary Passes through the Data

You should avoid reading or writing data more than necessary in order to minimize I/O operations.

There are a variety of techniques that you can use. For example, use a single DATA step to create multiple output data sets from one pass of the input data, rather than using multiple DATA steps to process the input data each time that you create an output data set. Create sorted subsets by subsetting data with the SORT procedure rather than subsetting data in a DATA step and then sorting. Change variable attributes by using PROC DATASETS rather than a DATA step.

Review the related comparative examples:

- “Comparative Example: Creating Multiple Subsets of a SAS Data Set” on page 782
- “Comparative Example: Creating a Sorted Subset of a SAS Data Set” on page 784
- “Comparative Example: Changing the Variable Attributes of a SAS Data Set” on page 785

## Reading and Writing Only Essential Data

If you process fewer observations and variables, SAS performs fewer I/O operations. To limit the number of observations that are processed, you can use the subsetting IF statement and the WHERE statement. Best programming practices can be applied if you understand other differences between subsetting IF and WHERE statements. You can also improve performance by applying OBS= and FIRSTOBS= processing with a WHERE statement.

To select observations when reading data from external files, position a subsetting IF statement in a DATA step so that it reads only the variables that are needed to select the subset before reading all the data. This can reduce the overhead required to process data.

To limit the number of variables that are processed, you can use

- the DROP and KEEP statements
- the DROP= and KEEP= data set options.

In the SET statement, the DROP= or KEEP= data set option controls which variables are read and subsequently processed. In the DATA statement, the DROP= or KEEP= data set option controls which variables are written to a data set after processing. Using the SET statement with these options is the most efficient and best practice.

Review the related comparative examples:

- “Comparative Example: Creating a Subset of a SAS Data Set” on page 787
- “Comparative Example: Creating a Subset of Data by Reading Data from an External File” on page 790
- “Comparative Example: Creating a Report That Contains Average and Median Statistics” on page 794
- “Comparative Example: Creating a SAS Data Set That Contains Only Certain Variables” on page 796

## Storing SAS Data in SAS Data Sets

When you use SAS to repeatedly analyze or manipulate any particular group of data, create a SAS data set instead of reading the raw data each time.

Reading data from an external file versus reading from a SAS data set greatly increases CPU usage.

Review the related comparative example:

- “Comparative Example: Creating a SAS Data Set or Reading from an External File” on page 798

## Avoiding Unnecessary Procedure Invocation

Invoking procedures once rather than multiple times can be the most efficient way to process data. Several procedures enable you to create multiple reports by invoking the procedure only once.

Using a single DATASETS procedure instead of multiple DATASETS procedures to modify the descriptor portion of a data set results in a noticeable savings in both CPU and I/O operations. Also, you can take advantage of RUN-group processing to submit groups of statements without ending the procedure.

Review the related comparative example:

- “Comparative Example: Modifying the Descriptor Portion of SAS Data Sets” on page 802

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

- 1. Placing the subsetting IF statement at the top rather than near the bottom of a DATA step results in a savings in CPU usage. What happens if the subset is large rather than small?

- a. The savings in CPU usage increases as the subset grows larger because the I/O increases.

- b. The savings in CPU usage decreases as the subset grows larger. However, placing the subsetting IF statement at the top of a DATA step always uses fewer resources than placing it at the bottom.

- c. The savings in CPU usage remains constant as the subset grows larger. However, placing the subsetting IF statement near the bottom of a data set is preferable.

- d. The savings in CPU usage decreases as the subset grows larger. However, placing the subsetting IF statement near the bottom of a data set increases the I/O.

- 2. Which of the following statements is true about techniques that are used for modifying data and attributes?

- a. You can use PROC DATASETS to modify both data values and variable attributes.

- b. You can use PROC DATASETS to modify only data values.

- c. You can use the DATA step to modify both data values and variable attributes.

- d. You can use the DATA step to modify only variable attributes.

- 3. For selecting observations, is a subsetting IF statement or a WHERE statement more efficient? Why?

- a. A subsetting IF statement is more efficient because it loads all observations sequentially into the program data vector.

