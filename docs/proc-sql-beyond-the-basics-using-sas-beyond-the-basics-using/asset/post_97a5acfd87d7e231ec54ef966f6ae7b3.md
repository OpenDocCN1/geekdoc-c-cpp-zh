
## Creating Views

You use the CREATE VIEW statement in the SQL procedure to create a view. When the SQL processor reads the words CREATE VIEW, it expects to find a name assigned to the newly created view. The SELECT statement defines the names assigned to the view's columns as well as their order.

Views are often constructed so that the order of the columns is different from the base table. In the next example, a view is created with the columns appearing in a different order from the original MANUFACTURERS base table. The view's SELECT statement does not execute during this step because its only purpose is to define the view in the CREATE VIEW statement.

### SQL Code

```sql
PROC SQL;
   CREATE VIEW MANUFACTURERS_VIEW AS
   SELECT manuname, manum, manucity, manustat
   FROM MANUFACTURERS;
QUIT;
```

### SAS Log Results

```
PROC SQL;
   CREATE VIEW MANUFACTURERS_VIEW AS
   SELECT manuname, manum, manucity, manustat
   FROM MANUFACTURERS;
NOTE: SQL view WORK.MANUFACTURERS_VIEW has been defined.
QUIT;
PROCEDURE SQL used:
      real time           0.44 seconds
```

When you create a view, you can create columns that are not present in the base table from which you build your view. That is, you can create columns that are the result of an operation (addition, subtraction, multiplication, etc.) on one or more columns in the base tables. You can also build a view using one or more unmodified columns of one or more base tables. Columns created this way are referred to as derived columns or calculated columns. In the next example, suppose that you want to create a view that consists of the product name, inventory quantity, and inventory cost from the INVENTORY base table, and a derived column of average product costs that are stored in inventory.

### SQL Code

```sql
PROC SQL;
   CREATE VIEW INVENTORY_VIEW AS
   SELECT prodnum, invqty, invcost,
          invcost/invqty AS AverageAmount
   FROM INVENTORY;
QUIT;
```

### SAS Log Results

```
PROC SQL;
CREATE VIEW INVENTORY_VIEW AS
SELECT prodnum, invqty, invcost,
       invcost/invqty AS AverageAmount
FROM INVENTORY;
NOTE: SQL view WORK.INVENTORY_VIEW has been defined.
QUIT;
PROCEDURE SQL used:
real time 0.00 seconds
```

## Displaying a View's Contents

You would expect the CONTENTS procedure to display information about the physical characteristics of a SAS data library and its tables. But what you might not know is that the CONTENTS procedure can also be used to display information about a view. The output that is generated from the CONTENTS procedure shows that the view contains no rows (observations) by displaying a missing value in the Observations field and a member type of VIEW. The engine used is the SQLVIEW. The following example illustrates the use of the CONTENTS procedure in the Windows environment to display the INVENTORY_VIEW view's contents.

### SQL Code

```
PROC CONTENTS DATA=INVENTORY_VIEW;
RUN;
```

### SAS Output Results

### The CONTENTS Procedure

| Data Set Name | WORK.INVENTORY_VIEW | Observations | . |
| Member Type | VIEW | Variables | 4 |
| Engine | SQLVIEW | Indexes | 0 |
| Created | Wed, Sep 04, 2013 02:15:38 AM | Observation Length | 32 |
| Last Modified | Wed, Sep 04, 2013 02:15:38 AM | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | NO |
| Label | | | |
| Data Representation | Default | | |
| Encoding | Default | | |

### Alphabetic List of Variables and Attributes

| # | Variable | Type | Len | Flags | Format | Label |
| 4 | AverageAmount | Num | 8 | P- | | |
| 3 | invcost | Num | 6 | -C- | DOLLAR10.2 | Inventory Cost |
| 2 | invqty | Num | 3 | -C- | | Inventory Quantity |
| 1 | prodnum | Num | 3 | --- | | Product Number |

## Describing View Definitions

Because views consist of partially compiled executable statements, ordinarily you would not be able to read the code in a view definition. However, the SQL procedure provides a statement to inspect the contents of the executable instructions (stored query expression) that are contained within a view definition. Without this capability, a view's underlying instructions (PROC SQL code) would forever remain a mystery and would make the ability to modify or customize the query expressions next to impossible. Whether your job is to maintain or customize a view, the DESCRIBE VIEW statement is the way you review the statements that make up a view. Let's look at how a view definition is described.

The next example shows the DESCRIBE VIEW statement being used to display the INVENTORY_VIEW view's instructions. It should be noted that results are displayed in the SAS log and not in the Output window.

### SQL Code

```sql
PROC SQL;
   DESCRIBE VIEW INVENTORY_VIEW;
QUIT;
```

### SAS Log Results

```
PROC SQL;
   DESCRIBE VIEW INVENTORY_VIEW;
NOTE: SQL view WORK.INVENTORY_VIEW is defined as:
   select prodnum, invqty, invcost,
          invcost/invqty as AverageAmount
   from INVENTORY;
QUIT;
NOTE: PROCEDURE SQL used:
        real time           0.05 seconds
```

## Creating and Using Views in SAS

Views are accessed the same way that tables are accessed. The SQL procedure permits views to be used in SELECT queries, subsets, joins, other views, and DATA and PROC steps. Views can reference other views (as will be described in more detail in a later section of this chapter), but the referenced views must ultimately reference one or more existing base tables.

The only thing that cannot be done is to create a view from a table or view that does not already exist. When this is attempted, an error message is written in the SAS log that indicates that the view is being referenced recursively. An error occurs because the view that is being referenced directly (or indirectly) by it cannot be located or opened successfully. The next example shows the error that occurs when a view called NO_CAN_DO_VIEW is created from a non-existing view by the same name in a SELECT statement FROM clause.

### SQL Code

```sql
PROC SQL;
   CREATE VIEW NO_CAN_DO_VIEW AS
      SELECT *
      FROM NO_CAN_DO_VIEW;
   SELECT *
   FROM NO_CAN_DO_VIEW;
QUIT;
```

### SAS Log Results

```
PROC SQL;
CREATE VIEW NO_CAN_DO_VIEW AS
SELECT *
FROM NO_CAN_DO_VIEW;
NOTE: SQL view WORK.NO_CAN_DO_VIEW has been defined.
SELECT *
ERROR: From NO_CAN_DO_VIEW;
ERROR: The SQL View WORK.NO_CAN_DO_VIEW is referenced recursively.
QUIT;
NOTE: The SAS System stopped processing this step because of errors.
NOTE: PROCEDURE SQL used (Total process time):
real time 0.00 seconds
cpu time 0.01 seconds
```

## Views and SAS Procedures

In most cases but not all, views can be used just as input SAS data sets to the universe of available SAS procedures. In the first example, the INVENTORY_VIEW view is used as input to the MEANS procedure to produce simple univariate descriptive statistics for numeric variables. Accessing the INVENTORY_VIEW view is different from accessing the INVENTORY table because the view's internal compiled executable statements are processed providing current data from the underlying table to the view itself. The view statements and the statements and options from the MEANS procedure determine what information is produced.

The next example uses the INVENTORY_VIEW view as input to the MEANS procedure to produce simple univariate descriptive statistics for numeric variables. Accessing the INVENTORY_VIEW view is different from accessing the INVENTORY table because the view derives and provides current data from the underlying table to the view itself. The view statements and the statements and options from the MEANS procedure determine what information is produced.

### SAS Code

```
PROC MEANS DATA=INVENTORY_VIEW;
TITLE1 'Inventory Statistical Report';
TITLE2 'Demonstration of a View used in PROC MEANS';
RUN;
```

### SAS Log Results

```
PROC MEANS DATA=INVENTORY_VIEW;
TITLE1 'Inventory Statistical Report';
TITLE2 'Demonstration of a View used in PROC MEANS';
RUN;
NOTE: There were 7 observations read from the dataset WORK.INVENTORY.
NOTE: There were 7 observations read from the dataset WORK.INVENTORY_VIEW.
NOTE: PROCEDURE MEANS used:
real time 0.32 seconds
```

### Results

| Variable | Label | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|---|
| prodnum | Product Number | 7 | 3974.43 | 1763.50 | 1110.00 | 5004.00 |
| invqty | Inventory Quantity | 7 | 10.0000000 | 7.5055535 | 2.0000000 | 20.0000000 |
| invcost | Inventory Cost | 7 | 11357.14 | 17866.72 | 900.0000000 | 45000.00 |
| AverageAmount | | 7 | 917.1428571 | 1121.71 | 70.0000000 | 2800.00 |

The next example uses the INVENTORY_VIEW view as input to the PRINT procedure to produce a detailed listing of the values that are contained in the underlying base table.

Note: It is worth noting that, as with all procedures, all procedure options and statements are available by views.

### SAS Code

```
PROC PRINT DATA=INVENTORY_VIEW N NOOBS UNIFORM;
TITLE1 'Inventory Detail Listing';
TITLE2 'Demonstration of a View used in PROC PRINT';
format AverageAmount dollar10.2;
RUN;
```
