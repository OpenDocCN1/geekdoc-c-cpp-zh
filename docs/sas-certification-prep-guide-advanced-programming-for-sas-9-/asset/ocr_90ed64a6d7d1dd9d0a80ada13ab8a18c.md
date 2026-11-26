# Programming Techniques

# PROC MEANS with a BY Statement, Presorted

The following program creates a report for each value of the BY variable Order_Type. Each report contains the mean value for the variables Total_Retail_Price, CostPrice_Per_Unit, and Discount. The input data is presorted by the value of Order_Type.

```
proc means data=retail.orders mean;
   by order_type;
   var total_retail_price costprice_per_unit discount;
   freq quantity;
run;
```

# PROC MEANS with a CLASS Statement

The following program uses a CLASS statement to create a single, tabular report that includes the mean value of Total_Retail_Price, CostPrice_Per_Unit, and Discount for each category of Order_Type.

```
proc means data=retail.order_fact(keep=order_type
   quantity total_retail_price
   costprice_per_unit discount) mean;
   class order_type;
   var total_retail_price costprice_per_unit discount;
   freq quantity;
run;
```

# PROC MEANS with a CLASS Statement, Presorted

In the following program, the input data set Retail_Order_fact is presorted by the value of Order_Type. The PROC MEANS step uses a CLASS statement to create a single, tabular report that includes the mean value of Total_Retail_Price, CostPrice_Per_Unit, and Discount for each category of Order_Type.

```
proc means data=retail.orders(keep=order_type
   quantity total_retail_price
   costprice_per_unit discount) mean;
   class order_type;
   var total_retail_price costprice_per_unit discount;
   freq quantity;
run;
```