**Tip:** The %GLOBAL and %LOCAL statements override the default scope of a macro variable. Refer to the *SAS Macro Language: Reference* for more information.

To reference a macro variable, add a single ampersand as a prefix to the macro variable name. This allows SAS to substitute the value of the macro variable during the processing of the statement.

Macro variables initialized in the INTO clause of the SELECT statement follow the scoping rules of the %LET macro statement. When the INTO clause is processed, an appropriate symbol table is opened for the macro variables.

All values assigned to macro variables through an INTO clause are treated as text strings using a BEST12. format and case is preserved. Leading and trailing blanks are removed from values as they are assigned to the macro variables unless the NOTRIM option is specified.

**Tip:** The PROC SQL NOPRINT option prevents the generation of a result set from a query. It is useful when you are running a query only to obtain a set of macro variable values for input into a macro program.

In the next example, the macro variables created in the SQL query are passed to a macro program, that generates one or more reports. The total sales for the selected period are greater than $3000, and the average book price is greater than $25, causing two reports to be printed as shown in the second example following.

```
```sas
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';
PROC SQL noprint;

   SELECT sum(totsale), sum(quantity),
          mean(totsale/quantity)
   INTO :bksum, :bkamt, :bkprice
   FROM bluesky.orders
   WHERE ord_date between '01MAR2004'd and '30MAY2004'd;

%macro orderck;
   %if &bkprice > 25.00 %then %do;
      PROC SQL;
         TITLE1 "Average price per book > $25 for the
                 period";
         SELECT ord_date, clientno, prodcode,
                totsale format=comma10.,
                quantity format=comma6.
         FROM bluesky.orders
         WHERE ord_date between '01MAR2004'd and
               '30MAY2004'd;
   %end;
```
```