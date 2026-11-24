# TABLE 6.3: Classes for Accessing, Maintaining, and Displaying Data (Continued)

| Category | Class | Purpose and Comments |
|---|---|---|
| | SqlCeDataReader, SqlDataReader | To retrieve the rows returned by a command. Can be created only by the command's ExecuteReader method. Only one open data reader per SQL Server connection is allowed at a time |
| | SqlCeDataAdapter, SqlDataAdapter | To move data between a database and a DataTable. Contains up to four (SELECT, INSERT, UPDATE, and DELETE) command objects |
| | SqlCeCommandBuilder, SqlCommandBuilder | To reverse-engineer a simple SELECT statement to create the INSERT, UPDATE, and DELETE statements used by an adapter to move modified data from a DataTable back to the database |
| Provider-independent ADO.NET classes | DataSet | To provide a memory-resident database. Contains the provider-independent classes listed below |
| | DataTable | To provide a memory-resident table |
| | DataRow | To provide a row within a DataTable object. Contains the data. Has methods to access other rows in other tables based on DataRelation objects, such as the GetChildRows method |
| | DataView | To sort and filter the rows of a DataTable object. Primarily for use with data binding |
| | DataRelation | To specify the parent/child relationship between two DataTable objects |
| | UniqueConstraint | To constrain a DataTable object |
| | ForeignKeyConstraint | To constrain two DataTable objects |