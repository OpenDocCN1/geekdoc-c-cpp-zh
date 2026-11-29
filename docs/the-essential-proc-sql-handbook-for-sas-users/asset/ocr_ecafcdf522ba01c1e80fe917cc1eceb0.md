In the next example, a SELECT statement that counts the number of retrieved rows in the *orders* table between the relevant dates is included as the first step in the processing. The macro variable numrow is assigned the row count value, which is then referenced in the macro printck to control the number of loop iterations. The numbered list of macro variables has been increased to accommodate up to 50 values. Although this results in unassigned macro variables, it does not affect the processing of the macro. Unlike the previous example, none of the unassigned macro variables is referenced because the numrow variable is set to the exact number of assigned macro variables.

```
```sas
LIENAME bluesky "C:\\mydata\\bluesky bookstore\\";
PROC SQL;

SELECT count(clientno)
INTO :numrow
FROM bluesky.orders
WHERE ord_date between '01MAR2004'd and '30MAY2004'd;

SELECT clientno, totsale "Total sales", quantity "Total
quantity",
       totsale/quantity "Price per book"
INTO :client1 - :client50, :bksum1 - :bksum50,
     :bkam1 through :bkam50, :bkpr1 thru :bkpr50
FROM bluesky.orders
WHERE ord_date between '01MAR2004'd and '30MAY2004'd;

%macro printck;
  %do i=1 %to &numrow;
    %if &&bksum&i > 10000 %then %do;
      title "Client report - < $10,000 for the period";
      %put Client =  &client&i  Sales = &&bksum&i;
    %end;
  %end;
%mend printck;
%printck;
```
```

Such multistep processing can be useful when values are passed to a macro for processing. However, there are problems associated with using macro variables in this fashion within SELECT statements outside of macros.