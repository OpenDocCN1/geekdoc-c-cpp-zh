# Subsetting Using a WHERE Statement with the YEAR Function

This program segments the data set Retail.Order_fact into three smaller data sets by using a WHERE statement and the YEAR function. The three smaller data sets, Work.One, Work.Two, and Work.Three, are sorted by the value of Order_Date. The large data set is then re-created by concatenating the three smaller, sorted data sets. Interleaving is not required because the smaller data sets do not overlap each other on the sort key Order_Date.

```
proc sort data=retail.order_fact
   out=work.one;
   by order_date;
   where year(order_date) in (1998, 1999);
run;

proc sort data=retail.order_fact
   out=work.two;
   by order_date;
   where year(order_date) in (2000, 2001);
run;

proc sort data=retail.order_fact
   out=work.three;
   by order_date;
   where year(order_date) in (2002);
run;

data work.orders;
   set work.one work.two work.three;
run;
```

# Subsetting Using a WHERE Statement with a Date Constant

This program segments the data set Retail.Order_fact into three smaller data sets by using a WHERE statement with a date constant. The three smaller data sets, Work.One, Work.Two, and Work.Three, are sorted by the value of Order_Date. The large data set is then re-created by concatenating the three smaller, sorted data sets. Interleaving is not required because the smaller data sets do not overlap each other on the sort key Order_Date.

```
proc sort data=retail.order_fact
   out=work.one;
   by order_date;
   where order_date le '31Dec1999'd;
run;

proc sort data=retail.order_fact
   out=work.two;
   by order_date;
   where order_date between '01jan2000'd and
      '31dec2001'd;
run;

proc sort data=retail.order_fact
   out=work.three;
   by order_date;
   where order_date ge '01jan2002'd;
run;

data work.orders;
   set work.one work.two work.three;
run;
```