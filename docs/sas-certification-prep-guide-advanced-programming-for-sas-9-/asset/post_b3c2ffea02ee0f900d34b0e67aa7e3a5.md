
## Report 3: Sorted Detail Report

The sorted detail report lists the product ID, product name, and supplier name for all products, with observations sorted by the supplier country. The PROC PRINT program and PROC SQL program for producing this report are shown below:

| PROC PRINT | PROC SQL |
| :--- | :--- |
| proc sort data=company.products
   out=product;
   by supplier_country;
run;
proc print data=product;
   var product_id product_name
      supplier_name;
run; | proc sql;
   select product_id product_name
      supplier_name
   from company.products
   order by supplier_country;
quit; |

To sort the data, a PROC SORT step has been added to the PROC PRINT program, and an ORDER BY clause has been added to the PROC SQL program. In this situation, the PROC PRINT program is likely to use fewer CPU and memory resources than the PROC SQL program. The I/O resource usage should be approximately the same.

## Report 4: Sorted Subset Detail Report

The sorted subset detail report lists the product ID, product name, and supplier name for all products that come from Sweden (SE), with observations sorted by the supplier name. The PROC PRINT program and PROC SQL program for producing this report are shown below:

| PROC PRINT | PROC SQL |
| :--- | :--- |
| proc sort data=company.products
   (keep=Product_ID Product_Name
      Supplier_Name Supplier_Country)
   out=product;
   where supplier_country='SE';
   by supplier_name;
run;
proc print data=product;
   var product_id product_name
      supplier_name;
run; | proc sql;
   select product_id product_name
      supplier_name
   from company.products
   where supplier_country='SE'
   order by supplier_name;
quit; |

To sort the data, a PROC SORT step has been added to the PROC PRINT program. The PROC SORT step uses the KEEP= option to subset the observations, which improves efficiency. The PROC SQL step uses an ORDER BY clause for sorting and a WHERE clause for subsetting. In this situation, the CPU and memory usage for the PROC PRINT program and the PROC SQL program are about the same.

## Comparing Tools for Summarizing Data

### Overview

SAS provides a variety of tools for summarizing data. These summarization tools generate similar but not identical output, and they vary in efficiency. This section discusses the relative efficiency of the following summarization tools.

> Note: Throughout this section, all references to the MEANS procedure apply also to the SUMMARY procedure.

| Tool | Description |
| :--- | :--- |
| MEANS procedure or SUMMARY procedure | computes descriptive statistics for numeric variables<br>can produce a printed report and create an output data set |
| TABULATE procedure | produces descriptive statistics in a tabular format<br>can produce 1-, 2-, or 3-dimensional tables with descriptive statistics<br>can also create an output data set |
| REPORT procedure | combines features of the PRINT, MEANS, and TABULATE procedures with features of the DATA step in a single report-writing tool that can produce a variety of reports<br>can also create an output data set |
| SQL procedure | computes descriptive statistics for one or more SAS data sets or DBMS tables<br>can produce a printed report or create a SAS data set |
| DATA step | can produce a printed report<br>can also create an output data set |

> Note: You can also use the FREQ procedure and the UNIVARIATE procedure to generate summary data and create summary reports, but these procedures are not covered in this chapter. For more information about any of these summarization tools, see the SAS documentation.

You can use these tools to summarize data at the following levels:

| Level of Summarization | Tools |
| :--- | :--- |
| entire data set | any of the above |
| one class variable | any of the above<br>To group the data, PROC SQL uses the GROUP BY statement, and the DATA step uses the BY statement. |
| one or more combinations of class variables | • PROC MEANS (or PROC SUMMARY)<br>• PROC TABULATE |

## Comparing Resource Usage across Summarization Tools

When summarizing data for one or more class variables, the tools in each of the following groups are similar in resource usage:

- • PROC MEANS (or PROC SUMMARY), PROC REPORT, and PROC TABULATE
- • PROC SQL and the DATA step with PROC SORT.

However, the relative efficiency of the two groups of tools can vary based on the number of values of the CLASS variables. You need to test the techniques with your data.

## Comparative Example: Displaying Summary Statistics for One Class Variable

### Overview

Suppose you want to summarize the data set Retail.Orders by calculating the average quantity of products sold for each order type (each value of the class variable Order_Type). You can use the following techniques to produce the summary report:

- 1. PROC MEANS
- 2. PROC REPORT
- 3. PROC SORT and a DATA step
- 4. PROC SQL
- 5. PROC TABULATE.

The following programs show each of these techniques. You can use these samples as models for creating benchmark programs in your own environment. Your results might vary depending on the structure of your data, your operating environment, and the resources that are available at your site. You can also view general recommendations for summarizing data for one class variable.

### Programming Techniques

### PROC MEANS

This PROC MEANS step creates an output report that displays the mean quantity of products sold (the analysis variable Quantity) for each order type (the class variable Order_Type).

```
proc means data=retail.orders
   (keep=order_type quantity)
   mean maxdec=2;
   class order_type;
   var quantity;
run;
```

### PROC REPORT

This PROC REPORT step creates an output report that displays the mean quantity of products sold (the analysis variable Quantity) for each order type (the class variable Order_Type).

```
proc report data=retail.orders
   (keep=order_type quantity);
   column order_type quantity;
   define order_type / group width=13
      Order_Type;
   define quantity / mean format=5.2
      'Average Quantity'
      width=8;
run;
```

### PROC SORT and a DATA Step

This program uses a PROC SORT step and a DATA step to create an output report. The PROC SORT step specifies the variables to be included in the report, sorts the observations by the values of the variable Order_Type, and generates the temporary output data set Orders. The DATA step calculates the mean quantity of products sold (the analysis variable Quantity) for each order type (the class variable Order_Type) and displays these values in the temporary output report.

```
proc sort data=retail.orders
   (keep=order_type quantity)
   out=orders;
   by order_type;
run;

data _null_;
   set orders;
   by order_type;
   format average_order 5.2;
   if first.order_type then do;
      num=0;
      sum=0;
   end;
   num+1;
   sum+quantity;
   if last.order_type then do;
      average_order=sum / num;
      file print;
      put #5 'Order Type' @20 'Average Order';
      put;
      put @13 Order_type 1. @27 Average_order 5.2;
   end;
end;
run;
```

### PROC SQL

This PROC SQL step creates an output report that displays the mean quantity of products sold (the analysis variable Quantity) for each order type (the class variable Order_Type).

```
proc sql;
 select order_type,
 avg(quantity) label='Average Order'
 format=5.2
 from retail.orders
 group by order_type;
 quit;
```

### PROC TABULATE

This PROC TABULATE step creates an output report that displays the mean quantity of products sold (the analysis variable Quantity) for each order type (the class variable Order_Type).

```
proc tabulate data=retail.orders
 (keep=order_type quantity)
 format=comma10.2;
 class order_type;
 var quantity;
 table order_type, quantity*mean;
 run;
```

### General Recommendations

- When summarizing data for one class variable, test with your data to determine which summarization tools are most efficient to use.

## Using PROC MEANS to Display Summary Statistics for Combinations of Class Variables

To produce summary statistics for combinations of class variables, you can use PROC MEANS in the following ways. These techniques differ in resource usage.

| Combinations of Class Variables | Technique | Example |
| :--- | :--- | :--- |
| all possible combinations: | basic PROC MEANS step | proc means data=lib.dataset mean; class a b c; var salary; output out=summary1 mean=average; run; |
| c | | |
| b | | |
| b * c | | |
| a | | |
| a * c | | |
| a * b | | |
| a * b * c | | |
