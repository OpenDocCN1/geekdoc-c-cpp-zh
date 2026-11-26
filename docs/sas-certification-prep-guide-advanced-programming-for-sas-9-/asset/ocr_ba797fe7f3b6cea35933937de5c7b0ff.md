# Programming Techniques

+   * Segmenting by Observation

This program segments the data set Retail.Order_fact into three smaller data sets by observation number. The three smaller data sets, Work.One, Work.Two, and Work.Three, are sorted by the value of Order_Date. PROC APPEND cannot be used to re-create a large data set that was segmented using FIRSTOBS= and OBS=. Therefore, the large data set is re-created by interleaving the three smaller, sorted data sets.

```
proc sort data=retail.order_fact
   (firstobs = 1 obs = 1500000)
   out.work.one;
   by order_date;
run;

proc sort data=retail.order_fact
   (firstobs = 1500001 obs = 3000000)
   out.work.two;
   by order_date;
run;

proc sort data=retail.order_fact
   (firstobs = 3000001\
   out=work.three;
   by order_date;
run;

data work.orders;
   set work.one work.two work.three;
   by order_date;
run;
```