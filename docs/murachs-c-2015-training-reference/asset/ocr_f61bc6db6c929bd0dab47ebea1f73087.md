# The relationship between the Invoices and InvoiceLineItems tables

| InvoiceID | CustomerID | InvoiceDate | ProductTotal | SalesTax | Shipping | InvoiceTotal |
|---|---|---|---|---|---|---|
| 41 | 333 | 11/13/2015 12:0... | 57.5000 | 4.3125 | 3.7500 | 65.5625 |
| 42 | 666 | 11/13/2015 12:0... | 57.5000 | 4.3125 | 3.7500 | 65.5625 |
| 43 | 332 | 11/13/2015 12:0... | 56.5000 | 4.2375 | 3.7500 | 64.4875 |
| 44 | 555 | 11/13/2015 12:0... | 57.5000 | 4.3125 | 3.7500 | 65.5625 |
| 45 | 213 | 11/13/2015 12:0... | 57.5000 | 4.3125 | 3.7500 | 65.5625 |
| 46 | 20 | 11/13/2015 12:0... | 216.5000 | 16.2375 | 7.5000 | 240.2375 |
| 47 | 10 | 11/13/2015 12:0... | 237.5000 | 17.8125 | 8.7500 | 264.0625 |

| InvoiceID | ProductCode | UnitPrice | Quantity | ItemTotal |
|---|---|---|---|---|
| 41 | A46V | 57.5000 | 1 | 57.5000 |
| 42 | A46V | 57.5000 | 1 | 57.5000 |
| 43 | JAVP | 56.5000 | 1 | 56.5000 |
| 44 | A46V | 57.5000 | 1 | 57.5000 |
| 45 | A46V | 57.5000 | 1 | 57.5000 |
| 46 | A46V | 57.5000 | 1 | 57.5000 |
| 46 | DB2R | 45.0000 | 1 | 45.0000 |
| 46 | SQI2 | 57.5000 | 1 | 57.5000 |
| 46 | VB15 | 56.5000 | 1 | 56.5000 |
| 47 | A46V | 57.5000 | 1 | 57.5000 |
| 47 | DB2R | 45.0000 | 4 | 180.0000 |

# Concepts

+   • The tables in a relational database are related to each other through their key columns. For example, the InvoiceID column is used to relate the Invoices and InvoiceLineItems tables above. The InvoiceID column in the InvoiceLineItems table is called a *foreign key* because it identifies a related row in the Invoices table.

+   • Usually, a foreign key corresponds to the primary key in the related table. In SQL Server, however, a foreign key can also correspond to a unique key in the related table.

+   • When two tables are related via a foreign key, the table with the foreign key is referred to as the *foreign key table* and the table with the primary key is referred to as the *primary key table*.

+   • The relationships between the tables in a database correspond to the relationships between the entities they represent. The most common type of relationship is a *one-to-many relationship* as illustrated by the Invoices and InvoiceLineItems table. A table can also have a *one-to-one relationship* or a *many-to-many relationship* with another table.