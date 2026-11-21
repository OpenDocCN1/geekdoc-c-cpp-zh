# How the tables in a database are related

The tables in a relational database can be related to other tables by values in specific columns. The two tables shown in figure 12-2 illustrate this concept. Here, each row in the Categories table is related to one or more rows in the Products table. This is called a one-to-many relationship.

Typically, relationships exist between the primary key in one table and the foreign key in another table. The foreign key is simply one or more columns in a table that refer to a primary key in another table. In SQL Server, relationships can also exist between a unique key in one table and a foreign key in another table.

Although one-to-many relationships are the most common, two tables can also have a one-to-one or many-to-many relationship. If a table has a one-to-one relationship with another table, the data in the two tables could be stored in a single table. Because of that, one-to-one relationships are used infrequently.

In contrast, a many-to-many relationship is usually implemented by using an intermediate table, called a linking table, that has a one-to-many relationship with the two tables in the many-to-many relationship. In other words, a many-to-many relationship can usually be broken down into two one-to-many relationships.