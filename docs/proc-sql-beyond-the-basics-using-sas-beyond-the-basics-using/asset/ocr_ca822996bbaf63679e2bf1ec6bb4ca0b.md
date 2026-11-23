before September 1, 2000, with the following two-way join. As with this example, there is often more than one way to construct a join to extract the information that you want.

# SQL Code

```
PROC SQL;
   SELECT sum(inventory.invquantity)
      AS Products_Ordered_Before_09012000
   FROM INVENTORY I,
        INVENTORY I2
   WHERE inventory.orddate < mdy(09,01,00) AND
         invoice.prodnum = Inventory.prodnum;
QUIT;
```

# Results

| Products_Ordered_Before_09012000 |
|---|
| 8 |

To expand your understanding of joins with more than three tables, the following example illustrates a four-table join. Suppose that you want to know which products are being purchased and who is purchasing them. The next example shows a four-way inner join that combines data from the MANUFACTURERS, PRODUCTS, INVOICE, and CUSTOMERS tables.

# SQL Code

```
PROC SQL;
   SELECT products.prodname,
          products.prodtype,
          customers.custname,
          manufacturers.manuname
   FROM MANUFACTURERS,
        PRODUCTS,
        INVOICE,
        CUSTOMERS
   WHERE manufacturers.manunum = products.manunum AND
         manufacturers.manunum = invoice.manunum AND
         products.prodnum = invoice.prodnum AND
         invoice.custnum = customers.custnum;
QUIT;
```