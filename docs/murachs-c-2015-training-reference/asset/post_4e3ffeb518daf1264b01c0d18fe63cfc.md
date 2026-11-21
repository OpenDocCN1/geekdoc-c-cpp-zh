
## The relationship between the Invoices and InvoiceLineItems tables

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

## Concepts

- The tables in a relational database are related to each other through their key columns. For example, the InvoiceID column is used to relate the Invoices and InvoiceLineItems tables above. The InvoiceID column in the InvoiceLineItems table is called a *foreign key* because it identifies a related row in the Invoices table.

- Usually, a foreign key corresponds to the primary key in the related table. In SQL Server, however, a foreign key can also correspond to a unique key in the related table.

- When two tables are related via a foreign key, the table with the foreign key is referred to as the *foreign key table* and the table with the primary key is referred to as the *primary key table*.

- The relationships between the tables in a database correspond to the relationships between the entities they represent. The most common type of relationship is a *one-to-many relationship* as illustrated by the Invoices and InvoiceLineItems table. A table can also have a *one-to-one relationship* or a *many-to-many relationship* with another table.

## How the columns in a table are defined

When you define a column in a table, you assign properties to it as indicated by the design of the Products table in figure 17-5. The two most important properties for a column are Name, which provides an identifying name for the column, and Data Type, which specifies the type of information that can be stored in the column. With SQL Server, you can choose from system data types like the ones in this figure, and you can define your own data types that are based on the system data types. As you define each column in a table, you generally try to assign the data type that will minimize the use of disk storage because that will improve the performance of the queries later.

In addition to a data type, you must indicate whether the column can be null. Null represents a value that’s unknown, unavailable, or not applicable. It isn’t the same as an empty string or a zero numeric value. Columns that allow nulls often require additional programming, so many database designers avoid columns that allow nulls unless they’re absolutely necessary.

You can also assign a default value to each column. Then, that value is assigned to the column if another value isn’t provided. If a column doesn’t allow nulls and doesn’t have a default value, you must supply a value for the column when you add a new row to the table. Otherwise, an error will occur.

Each table can also contain a numeric column whose value is generated automatically by the DBMS. In SQL Server, a column like this is called an identity column. Identity columns are often used as the primary key for a table.

A check constraint defines the acceptable values for a column. For example, you can define a check constraint for the Invoices table in this figure to make sure that the ProductTotal column is greater than zero. A check constraint like this can be defined at the column level because it refers only to the column it constrains. If the check constraint for a column needs to refer to other columns in the table, however, it can be defined at the table level.

After you define the constraints for a database, they’re managed by the DBMS. If, for example, a user tries to add a row with data that violates a constraint, the DBMS sends an appropriate error code back to the application without adding the row to the database. The application can then respond to the error code.

An alternative to constraints is to validate the data that is going to be added to a database before the program tries to add it. That way, the constraints shouldn’t be needed and the program should run more efficiently. In many cases, both data validation and constraints are used. That way, the programs run more efficiently if the data validation routines work, but the constraints are there in case the data validation routines don’t work or aren’t coded.

## The Server Explorer design view window for the Invoices table

![](img/71238040e6ebdb807ff663de9d2d2b61_562_0.png)

## Common SQL Server data types

| Type | Description |
| :--- | :--- |
| bit | A value of 1 or 0 that represents a true or false value. |
| char, varchar, nchar, nvarchar | Any combination of letters, symbols, and numbers. |
| datetime, smalldatetime | Alphanumeric data that represents a date and time. Various formats are acceptable. |
| decimal, numeric | Numeric data that is accurate to the least significant digit. The data can contain an integer and a fractional portion. |
| float, real | Floating-point values that contain an approximation of a decimal value. |
| bigint, int, smallint, tinyint | Numeric data that contains only an integer portion. |
| money, smallmoney | Monetary values that are accurate to four decimal places. |

## Description

- The _data type_ that's assigned to a column determines the type of information that can be stored in the column. Depending on the data type, the column definition can also include its length, precision, and scale.

- Each column definition also indicates whether or not the column can contain _null values_. A null value indicates that the value of the column is not known.

- A column can be defined with a _default value_. Then, that value is used for the column if another value isn't provided when a row is added to the table.

- A column can also be defined as an _identity column_. An identity column is a numeric column whose value is generated automatically when a row is added to the table.

- To restrict the values that a column can hold, you define _check constraints_. Check constraints can be defined at either the column level or the table level.

## Note

- When you select a column in design view, its properties are displayed in the Properties window. Then, you can use this window to change any of the properties of the column, including those that aren't displayed in design view.

## The design of the MMABooks database

Now that you’ve seen how the basic elements of a relational database work, figure 17-6 shows the design of the MMABooks database that I’ll use in the programming examples throughout this section. Although this database may seem complicated, its design is actually much simpler than most databases you’ll encounter when you work on actual database applications.

The purpose of the MMABooks database is to track invoices for a small book publisher. The top-level table in this database is the Customers table, which contains one row for each of the customers who have purchased books. This table records the name and address for each customer. The primary key for the Customers table is the CustomerID column. This column is an identity column, so SQL Server automatically generates its value whenever a new customer is created.

Information for each invoice is stored in the Invoices table. Like the Customers table, the primary key for this table, InvoiceID, is an identity column. To relate each invoice to a customer, the Invoices table includes a CustomerID column. A foreign key constraint is used to enforce this relationship and maintain referential integrity. That way, an invoice can’t be added for a customer that doesn’t exist. The foreign key constraint also causes deletes to be cascaded from the Customers table to the Invoices table.

The InvoiceLineItems table contains the line item details for each invoice. The primary key for this table is a combination of the InvoiceID and ProductCode columns. The InvoiceID column relates each line item to an invoice, and a foreign key constraint that cascades updates and deletes from the Invoices table is defined to enforce this relationship. The ProductCode column relates each line item to a product in the Products table and gives each line item a unique primary key value.

The Products table records information about the company’s products. The primary key for this table is the ProductCode column, which can contain a 10-character code. In addition to the product code, each product row contains a description of the product, the unit price, and the number of units currently on hand.

The Customers table is also related to the States table through its State column. The States table contains the state name and the 2-letter state code for each state. Its primary key is the StateCode column.

The final table in the MMABooks database, OrderOptions, contains information that’s used to calculate the sales tax and shipping charges that are applied to each invoice. Because this table consists of a single row, it doesn’t have a primary key.
