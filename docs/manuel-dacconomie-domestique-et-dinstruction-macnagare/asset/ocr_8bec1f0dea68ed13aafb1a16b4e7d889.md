> **MORE INFO BULK INSERT**
> 
> You can find out more about the BULK INSERT statement at http://msdn.microsoft.com/en-us/library/ms188365(SQL.110).aspx.

# Importing Data by Using OPENROWSET(BULK)

OPENROWSET(BULK) enables you to connect to an OLE DB data source to retrieve data. You use OPENROWSET(BULK...) when using an INSERT statement with a SELECT...FROM clause. You provide the full details of how to connect to the data source as parameters for the OPENROWSET function. This function provides you with an alternative to accessing tables on a linked server and is suitable when you need to perform one-off importation of data from a remote source. You reference OPENROWSET(BULK) in a FROM clause of a query in the same way that you would reference a table name; for example: SELECT * FROM OPENROWSET(BULK...).

> **MORE INFO BULK INSERT AND OPENROWSET(BULK)**
> 
> You can find out more about the BULK INSERT and OPENROWSET(BULK) statements at http://msdn.microsoft.com/en-us/library/ms175915(SQL.110).aspx.

# Using Format Files

Format files map data file fields to the columns of a table. You use a format file with bcp, BULK INSERT, or OPENROWSET(BULK...) when importing data from a file that uses fixed-width or character-terminated fields. SQL Server 2012 supports two types for format files. Previous versions of SQL Server support non-XML format files, and Microsoft recommends that you use XML syntax for new format files.

You use the bcp utility to create a format file. Instead of specifying a data file path, use nul. You use the -x option to specify that the XML format is being used. You specify the field terminator by using the -t option. In the following example, a format file is being created for the AdventureWorks2012.HumanResources.Employee table in which the field terminator will be the comma (,) character.

```
bcp AdventureWorks2012.HumanResources.Employee format nul -c -x -f Employee-c.xml -t, -T
```

> **MORE INFO FORMAT FILES**
> 
> You can find out more about using format files for bulk import operations at http://msdn.microsoft.com/en-us/library/ms178129(SQL.110).aspx.