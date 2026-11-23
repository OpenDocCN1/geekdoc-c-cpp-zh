# Results

# The CONTENTS Procedure

| # | Variable | Type | Len | Format | Label |
|---|---|---|---|---|---|
| 3 | MANUNUM | Num | 8 | | Manufacturer Number |
| 5 | PRODCOST | Num | 8 | DOLLAR9.2 | Product Cost |
| 2 | PRODNAME | Char | 25 | | Product Name |
| 1 | PRODNUM | Num | 8 | | Product Number |
| 4 | PRODTYPE | Char | 15 | | Product Type |

As before, to conserve storage space you can use a LENGTH statement in a DATA step to override the default 8-byte column definition for numeric columns.

# DATA Step Code

```
DATA PRODUCTS;
   LENGTH PRODNUM MANUNUM 3.
      PRODCOST 5.;
   SET PRODUCTS (DROP=PRODNUM MANUNUM PRODCOST);
   LABEL PRODNUM = 'Product Number'
      MANUNUM = 'Manufacturer Number'
      PRODCOST = 'Product Cost';
   FORMAT PRODCOST DOLLAR9.2;
RUN;
```