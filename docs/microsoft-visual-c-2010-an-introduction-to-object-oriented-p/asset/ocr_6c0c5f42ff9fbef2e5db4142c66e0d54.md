# Understanding Relational Database Fundamentals

+   1. Files are composed of related records, and records are composed of fields.
+   2. In a database, files often are called tables because you can arrange their contents in rows and columns.
+   3. Key fields always are defined as a single table column.

> The False statement is #3. Key fields often are defined as a single table column, but keys can be constructed from multiple columns. A key constructed from multiple columns is a composite key.

# Creating Databases and Table Descriptions

> When you save a table description, many database management programs suggest a default, generic name such as Table1. Usually, a more descriptive name is more useful as you continue to create objects.

Creating a useful database requires a lot of planning and analysis. You must decide what data will be stored, how that data will be divided between tables, and how the tables will interrelate. Before you create any tables, you must create the database itself. With most database software packages, creating the database that will hold the tables requires nothing more than providing a name for the database and indicating the physical location, perhaps a hard disk drive, where the database will be stored. When you save a table, one convention recommends you use a name that begins with the prefix “tbl”—for example, tblCustomers. Your databases often become filled with a variety of objects—tables, forms that users can use for data entry, reports that organize the data for viewing, queries that select subsets of data for viewing, and so on. Using naming conventions, such as beginning each table name with a prefix that identifies it as a table, helps you to keep track of the various objects in your system.

> Beginning table names with the “tbl” prefix is part of the Leszynski naming convention (LNC). This convention is most popular with Microsoft Access users and Visual Basic programmers. This format is just a convention, and is not required by any database. Your instructor or supervisor might approve of a different convention.

Before you can enter any data into a database table, you must design the table. At minimum, this involves two tasks:

+   * You must decide what columns your table needs, and provide names for them.
+   * You must provide a data type for each column.

For example, assume you are designing a customer database table. Figure 15-2 shows some column names and data types you might use.