# PROC SORT and PROC MEANS with a BY Statement

In the following program, the PROC SORT step first sorts the input data set Retail_Order_fact by the value of Order_Type. The PROC MEANS step then creates a report for each value of Order_Type. Each report contains the mean value for the variables Total_Retail_Price, CostPrice_Per_Unit, and Discount.

```
proc sort data=retail.order_fact (keep=order_type
                                  quantity total_retail_price
                                  costprice_per_unit discount) out=retail.orders;
    by order_type;
run;

proc means data=retail.orders mean;
    by order_type;
    var total_retail_price costprice_per_unit discount;
    freq quantity;
run;
```

# General Recommendations

+   - If you cannot sort the data, use the CLASS statement.
+   - Do not presort the data for use with a CLASS statement. Presorting the data does not provide a significant benefit.

# Using the SORTEDBY= Data Set Option

If you are working with input data that is already sorted, you can specify how the data is ordered by using the SORTEDBY= data set option.

General form, SORTEDBY= data set option:

```
SORTEDBY=by-clause </collate-name> | _NULL_
where
by-clause
    indicates the data order.
collate-name
    names the collating sequence that is used for the sort.
_NULL_
    removes any existing sort information.
```

Note: By default, the collating sequence is that of your operating environment. For details on collating sequences, see the SAS documentation for your operating environment.

Although the SORTEDBY= option does not sort a data set, it sets the value of the Sorted flag. It does not set the value of the Validated sort flag. (PROC SORT sets the Validated sort flag.) To see the values of these flags (YES or NO), use PROC CONTENTS.

```
proc contents data=company.transactions;
run;
```