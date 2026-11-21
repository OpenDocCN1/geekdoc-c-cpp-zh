# # An introduction to relational databases

In 1970, Dr. E. F. Codd developed a model for what was then a new and revolutionary type of database called a _relational database_. This type of database eliminated some of the problems that were associated with standard files and other database designs. By using the relational model, you can reduce data redundancy, which saves disk storage and leads to efficient data retrieval. You can also view and manipulate data in a way that is both intuitive and efficient. Today, relational databases are the de facto standard for database applications.

# ## How a table is organized

The model for a relational database states that data is stored in one or more _tables_. It also states that each table can be viewed as a two-dimensional matrix consisting of _rows_ and _columns_. This is illustrated by the relational table in figure 17-3. Each row in this table contains information about a single product.

In practice, the rows and columns of a relational database table are sometimes referred to by the more traditional terms, _records_ and _fields_. In fact, some software packages use one set of terms, some use the other, and some use a combination.

If a table contains one or more columns that uniquely identify each row in the table, you can define these columns as the _primary key_ of the table. For instance, the primary key of the Products table in this figure is the ProductCode column.

In this example, the primary key consists of a single column. However, a primary key can also consist of two or more columns, in which case it’s called a _composite primary key_.

In addition to primary keys, some database management systems let you define additional keys that uniquely identify each row in a table, called _non-primary keys_. In SQL Server, these keys are also called _unique keys_, and they’re implemented by defining _unique key constraints_ (also known simply as _unique constraints_). The only difference between a unique key and a primary key is that a unique key can be null and a primary key can’t.

_Indexes_ provide an efficient way to access the rows in a table based on the values in one or more columns. Because applications typically access the rows in a table by referring to their key values, an index is automatically created for each key you define. However, you can define indexes for other columns as well. If, for example, you frequently need to sort the rows in the Products table by the Description column, you can set up an index for that column. Like a key, an index can include one or more columns.