# How the tables in a database are related

The tables in a relational database can be related to other tables by values in specific columns. The two tables shown in figure 17-4 illustrate this concept. Here, each row in an Invoices table is related to one or more rows in an InvoiceLineItems table. This is called a one-to-many relationship.

Typically, relationships exist between the primary key in one table and the foreign key in another table. The foreign key is simply one or more columns in a table that refer to a primary key in another table. In SQL Server, relationships can also exist between a unique key in one table and a foreign key in another table. For simplicity, though, I’ll assume relationships are based on primary keys.

Although it isn’t apparent in this figure, the InvoiceLineItems table has a composite primary key that consists of two columns: InvoiceID and ProductCode. As a result, any row in the InvoiceLineItems table can be uniquely identified by a combination of its invoice ID and product code. However, the InvoiceLineItems table can have more than one row for a given invoice ID and more than one row for a given product code.

One-to-many relationships are the most common type of database relationships. However, two tables can also have a one-to-one or many-to-many relationship. If a table has a one-to-one relationship with another table, the data in the two tables could be stored in a single table. Because of that, one-to-one relationships are used infrequently.

In contrast, a many-to-many relationship is usually implemented by using an intermediate table, called a linking table, that has a one-to-many relationship with the two tables in the many-to-many relationship. In other words, a many-to-many relationship can usually be broken down into two one-to-many relationships.