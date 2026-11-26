# # Inserting Rows of Data into a Table

# ## Overview

After you have created an empty table, you will want to insert rows of data. You might also want to insert additional rows of data into tables that already contain data. You can use the INSERT statement in three different ways to insert rows of data into existing tables, either empty or populated.

> > Note: You can also use the INSERT statement to insert rows of data in a single table that underlies a PROC SQL view. To learn more about PROC SQL views, see “Creating and Managing Views Using PROC SQL” on page 260.

| Method of Inserting Row | Example |
| :--- | :--- |
| insert values by column name by using the SET clause | proc sql;
 insert into work.discount
 set destination='LIR';
 begindate='01MAR2000'd,
 enddate='05MAR2000'd,
 discount=.33;
 set destination='CHI';
 begindate='03MAR2000'd,
 enddate='10MAR2000'd,
 discount=.15;
 quit; |
| insert lists of values by using the VALUES clause | proc sql;
 insert into work.discount (destination,
 begindate,enddate,discount)
 values ('LIR','01MAR2000'd,
 '05MAR2000'd,.33)
 values ('CHI','03MAR2000'd,
 '10MAR2000'd,.15);
 quit; |
| insert rows that are copied from another table by using a query result | proc sql;
 insert into payrollchanges2
 select empid,salary,dateofhire
 from sasuser.payrollmaster
 where empid in ('13199','1350','1401');
 quit; |

In each method, the INSERT statement inserts new rows of data into the table. To indicate that the rows have been inserted, the SAS log displays a message similar to the following.

# ### Table 5.12 SAS Log

NOTE: 1 row was inserted into WORK.DISCOUNT.

Here is information on how to use each of these methods to insert rows of data into a table.