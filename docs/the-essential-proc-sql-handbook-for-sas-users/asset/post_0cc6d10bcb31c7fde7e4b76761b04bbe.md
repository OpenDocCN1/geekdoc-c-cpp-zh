
```sas
%if &bksum < 10000 %then %do;
    PROC SQL;
        TITLE1 "Total sales < $10,000 for the period";
        SELECT clientno, prodcode,
            totalsale format=comma10.
        FROM bluesky.orders
        WHERE ord_date between '01MAR2004'd and
            '30MAY2004'd;
    %end;
%if &bkamt > 3000 %then %do;
    PROC SQL;
        TITLE1 "Total quantity sold > 3000 for the period";
        SELECT clientno, prodcode,
            quantity format=comma6.
        FROM bluesky.orders
        WHERE ord_date between '01MAR2004'd and
            '30MAY2004'd;
    %end;
```

```sas
%mend orderck;
%orderck;
%put _LOCAL_;
%put _GLOBAL_;
```

## Report 1:

### Average price per book > $25 for the period

| ord_date | clientNo | prodCode | totalsale | quantity |
|---|---:|---:|---:|---:|
| 08APR04 | 4008 | 200507 | 1,490 | 20 |
| 10APR04 | 6090 | 300456 | 798 | 55 |
| 12APR04 | 2010 | 200145 | 39,375 | 700 |
| 12APR04 | 2010 | 400128 | 41,820 | 1,230 |
| 12APR04 | 5005 | 500238 | 4,450 | 200 |
| 12APR04 | 7008 | 600489 | 138 | 25 |
| 05MAY04 | 2010 | 600125 | 8,580 | 600 |
| 11MAY04 | 4008 | 400345 | 2,150 | 25 |
| 12MAY04 | 3007 | 100890 | 17,940 | 260 |

## Report 2:

### Total quantity sold > 3000 for the period

| clientNo | prodCode | quantity |
|---|---:|---:|
| 4008 | 200507 | 20 |
| 6090 | 300456 | 55 |
| 2010 | 200145 | 700 |
| 2010 | 400128 | 1,230 |
| 5005 | 500238 | 200 |
| 7008 | 600489 | 25 |
| 2010 | 600125 | 600 |
| 4008 | 400345 | 25 |
| 3007 | 100890 | 260 |

**Tip:** Why the extra PROC SQL invocation statements in the above query? The first PROC SQL statement includes the NOPRINT option so that the SELECT statement assigns the macro variables and does not generate output. Since there is no way to know in advance which of the remaining SELECT statements will be executed, a PROC SQL statement appears before each.

The %PUT statements included in the previous query generate a list of the currently defined local and global macro variables as shown in the following example. Notice that in addition to the macro variables created by the INTO clause, four additional variables, SQLXOBS, SQLRC, SQLOBS, and SQLOOPS are reported. These automatic variables are created when PROC SQL is invoked and they are reported as user-defined variables.

**Tip:** The PROC SQL automatic macro variables SQLXOBS, SQLRC, SQLOBS, and SQLOOPS are discussed in more detail later in this chapter.

### SAS log:

```text
GLOBAL SQLOBS 9
GLOBAL SQLOOPS 20
GLOBAL BKPRICE 41.81111
GLOBAL SQLXOBS 0
GLOBAL SQLRC 0
GLOBAL BKAMT     3115
GLOBAL BKSUM   116740
```

Macro variables can be referenced indirectly through the use of multiple ampersands. Two ampersands added to a variable name cause SAS to substitute a single ampersand when the statement is processed. This enables the use of a macro variable defined in a previous step within a macro.

Notice that in the next example we now have the ability to compare numerous macro variable values to a constant using a loop. Each of the macro variables is referenced by an increasing value of an index variable i. With each increase of the index variable, the value of the macro variable retrieved from another row of the table is referenced.

The SAS log output from the macro program showing a list of client number and sales figures is included in the example. The %PUT statement is included in a loop inside a macro program causing a separate entry for each row meeting the criteria to be printed.

```sas
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';
PROC SQL;

SELECT   clientno, totsale "Total sales" , quantity "Total
         quantity",
         totsale/quantity "Price per book" format=6.2
INTO     :client1 - :client10, :bksum1 - :bksum10,
         :bkam1 through :bkam10, :bkpri thru :bkpri10
FROM     bluesky.orders
WHERE    ord_date between '01MAR2004'd and '30MAY2004'd;

%macro printck;
   %do i=1 %to 10;
      %if &bksum&i > 10000 %then %do;
         TITLE "Client report: Sales < $10,000 for the
                period";
         %put Client =  &client&i Sales = &bksum&i;
      %end;
   %end;
%mend printck;
%printck;
```

### SAS log:

| Client | Sales |
|---|---|
| 6090 | 797.5 |
| 2010 | 39375 |
| 2010 | 41820 |
| 7008 | 137.5 |
| 3007 | 17940 |

In the previous query, 10 macro variables were created to hold the values from the rows retrieved by the SELECT statement. However, as seen in the next example, there are actually 14 rows returned by the query.

**Client report: Sales < $10,000 for the period**

| clientNo | Total sales | Total quantity | Price per book |
|---:|---:|---:|---:|
| 4008 | 1490 | 20 | 74.50 |
| 6090 | 797.5 | 55 | 14.50 |
| 2010 | 39375 | 700 | 56.25 |
| 2010 | 41820 | 1230 | 34.00 |
| 5005 | 4450 | 200 | 22.25 |
| 7008 | 137.5 | 25 | 5.50 |
| 2010 | 8580 | 600 | 14.30 |
| 4008 | 2150 | 25 | 86.00 |
| 3007 | 17940 | 260 | 69.00 |

If the SELECT statement were modified to assign values to more macro variables than the query is expected to generate, all of the retrieved rows would be accommodated. However, many of the macro variables would not be created or initialized. A warning message is generated if an uninitialized macro variable is referenced.

The next example contains the same query as the previous example. However, in this INTO clause 20 macro variables are created although the SELECT statement retrieves only 14 rows. Notice that creation of unassigned macro variables in the query does not generate a warning message. A warning is generated, however, when the %PUT statement references the first nonassigned macro variable, the 15th.

```sas
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';
PROC SQL;

SELECT clientno, totsale "Total sales" , quantity "Total
       quantity",
       totsale/quantity "Price per book"
   INTO :client1 - :client20, :bksum1 - :bksum20,
        :bkam1 through :bkam20, :bkpr1 thru :bkpr20
   FROM bluesky.orders
   WHERE ord_date between '01MAR2004'd and '30MAY2004'd;
%macro printck;
   %do i=1 %to 20;
      %put Client =  &&client&i;
   %end;
%mend printck;
%printck;
```

### SAS log:

```text
Client = 3007
Client = 7008
Client = 8003
Client = 8003
Client = 4008
Client = 4008
Client = 6090
Client = 2010
Client = 2010
Client = 5005
Client = 7008
Client = 2010
Client = 4008
Client = 3007
WARNING: Apparent symbolic reference CLIENT15 not resolved.
Client = &client15
WARNING: Apparent symbolic reference CLIENT16 not resolved.
Client = &client16
WARNING: Apparent symbolic reference CLIENT17 not resolved.
Client = &client17
WARNING: Apparent symbolic reference CLIENT18 not resolved.
Client = &client18
WARNING: Apparent symbolic reference CLIENT19 not resolved.
Client = &client19
WARNING: Apparent symbolic reference CLIENT20 not resolved.
Client = &client20
```

**Tip:** With SAS Version 9, it is now possible to create macro variables with leading zeros such as client01. More information on SAS Version 9 enhancements is included in Chapter 8, “PROC SQL Enhancements in Version 9.”

In the previous example, the unassigned macro variables generated a warning in the SAS log each time the %PUT statement was encountered and processing continued. However, unassigned macro variables can also generate error messages and stop processing. In the next example, 50 macro variables are assigned in the SELECT statement to ensure that all row values are captured. The problem arises in the macro printck with the comparison of a blank string to a numeric value.

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;
   SELECT   clientno, totsale "Total sales", quantity "Total
            quantity",
            totsale/quantity "Price per book"
   INTO     :client1 - :client50, :bksum1 - :bksum50,
            :bkam1 through :bkam50, :bkpr1 thru :bkpr50
   FROM     bluesky.orders
   WHERE    ord_date between '01MAR2004'd and '30MAY2004'd;

   %macro printck;
      %do i=1 %to 50;
         %if &bksum&i > 10000 %then %do;
            title "Client report - < $10,000 for the period";
            %put Client =   &client&i  Sales = &bksum&i;
         %end;
      %end;
   %mend printck;
   %printck;
```

### SAS log:

```text
Client =   7008  Sales = 11700
Client =   8003  Sales = 15312.5
Client =   6090  Sales = 797.5
Client =   2010  Sales = 39375
Client =   2010  Sales = 41820
Client =   7008  Sales = 137.5
Client =   3007  Sales = 17940
WARNING: Apparent symbolic reference BKSUM15 not resolved.
ERROR: A character operand was found in the %EVAL function or %IF
       condition where a numeric operand is required. The
       condition was: &bksum&i > 10000
ERROR: The macro PRINTCK will stop executing.
```

Several options are available to overcome this problem. First, the number of rows retrieved by a SELECT statement can be assigned to a single value macro and referenced in later macro processing. Another option is to use the automatic macro variable SQLOBS that stores the number of rows retrieved. Finally, the total number of rows in a table may be taken from the dictionary table tables.
