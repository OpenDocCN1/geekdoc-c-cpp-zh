# SAS Log Results

```
PROC SQL;
INSERT INTO PRODUCTS_VIEW
VALUES(1701,"Travel Laptop SE",'Laptop',4200.00);
ERROR: The new values do not satisfy the view's where expression.
This update or add is not allowed.
NOTE: This insert failed while attempting to add data from VALUES
clause 1 to the dataset.
NOTE: Deleting the successful inserts before error noted above to
restore table to a consistent state.
NOTE: QUIT;
NOTE: The SAS System stopped processing this step because of errors.
NOTE: PROCEDURE SQL used:
real time 0.04 seconds
```

Views will not accept new rows added to a base table when the number of columns in the VALUES clause does not match the number of columns defined in the view, unless the columns that are being inserted are specified. In the next example, a partial list of columns for a row of data is inserted with a VALUES clause. Because the inserted row of data does not contain a value for product cost, the new row will not be added to the PRODUCTS table. The resulting error message indicates that the VALUES clause has fewer columns specified than exist in the view itself, as shown in the SAS log.

# SQL Code

```
PROC SQL;
INSERT INTO SOFTWARE_PRODUCTS_VIEW
VALUES(6003,'Cleanup Software','Software');
QUIT;
```

# SAS Log Results

```
PROC SQL;
INSERT INTO SOFTWARE_PRODUCTS_VIEW
VALUES(6003,'Cleanup Software','Software');
ERROR: VALUES clause 1 attempts to insert fewer columns than specified
after the INSERT table name.
QUIT;
NOTE: The SAS System stopped processing this step because of errors.
NOTE: PROCEDURE SQL used:
real time 0.00 seconds
```

Suppose that a view called SOFTWARE_PRODUCTS_TAX_VIEW was created with the sole purpose of deriving each software product's sales tax amount.