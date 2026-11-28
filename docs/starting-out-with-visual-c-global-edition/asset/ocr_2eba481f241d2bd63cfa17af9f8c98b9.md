so we will select from the data types provided by that DBMS. Table 11-1 lists a few of the Microsoft SQL Server data types and shows the C# data type with which each is generally compatible.

> NOTE: Table 11-1 shows the data types that you will most often use while learning. These are only a small number of the data types provided by Microsoft SQL Server, however.

# TABLE 11-1 A few of the Microsoft SQL Server data types

| SQL Server Data Type | Description | Corresponding C# or .NET Framework Data Type |
| :--- | :--- | :--- |
| bit | True/False values | bool |
| datetime | A date and a time | DateTime |
| decimal (t, d) | A decimal value with t total digits and d digits appearing after the decimal point | decimal |
| float | Real numbers | double |
| int | An integer number | int |
| money | Values that represent currency | decimal |
| nchar (n) | A fixed-length Unicode string with a maximum length of n characters | string |
| nvarchar (n) | A variable-length Unicode string with a maximum length of n characters | string |

> NOTE: The nchar(n) and nvarchar(n) data types are both used to store strings. An nchar(n) column is fixed in length and will always use n characters of space in the database. An nvarchar(n) column is variable in length, and the amount of space it uses in the database will be enough to accommodate the piece of data it holds, up to n characters.

# Primary Keys

Most database tables have a primary key, which is a column that can be used to identify a specific row. The column that is designated as the primary key must hold a unique value for each row. Here are some examples:

+   * A table stores employee data, and one of the columns holds employee ID numbers. Because each employee's ID number is unique, this column can be used as the primary key.
+   * A table stores product data, and one of the columns holds the product number. Because each product has a unique product number, this column can be used as the primary key.
+   * A table stores invoice data, and one of the columns holds invoice numbers. Each invoice has a unique invoice number, so this column can be used as a primary key.