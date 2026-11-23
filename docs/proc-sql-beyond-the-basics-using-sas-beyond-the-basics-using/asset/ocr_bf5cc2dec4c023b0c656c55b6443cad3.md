# SQL Code

```
PROC SQL;
CREATE VIEW INVENTORY_VIEW AS
SELECT PRODNUM, INVQTY, INVENTORY_STATUS
FROM INVENTORY;
QUIT;
```

The PROC CONTENTS output below shows the positioning of the columns in the new view including the new INVENTORY_STATUS column that was added earlier.

# Results

| # | Variable | Type | Len | Label |
|---|---|---|---|---|
| 1 | prodnum | Num | 3 | Product Number |
| 2 | invqty | Num | 3 | Inventory Quantity |
| 3 | INVENTORY_STATUS | Char | 12 | |

# Changing a Column's Length

Column definitions (length, informat, format, and label) can be modified with the MODIFY clause in the ALTER TABLE statement. PROC SQL enables a character or numeric column to have its length changed. In the next example, suppose that you want to reduce the length of the character column MANUFACTURER in the MANUFACTURERS table from 20 bytes to a length of 15 bytes in order to conserve space. The CHAR column-definition is used in the MODIFY clause in the ALTER TABLE statement to redefine the length of the column.

# SQL Code

```
PROC SQL;
ALTER TABLE MANUFACTURERS
MODIFY MANUFACTURER CHAR(15);
QUIT;
```

# SAS Log Results

```
PROC SQL;
ALTER TABLE MANUFACTURERS
MODIFY MANUFACTURER CHAR(15);
NOTE: Table WORK.MANUFACTURERS has been modified, with 4 columns.
QUIT;
NOTE: PROCEDURE SQL used:
real time 0.50 seconds
```