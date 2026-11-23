To connect to ERP.mdf, you can use “data source” property in connection string as below example.

# Connection String - XAML Code

```
string databasePath = @"data source=(LocalDB)\\MSSQLLocalDB;
attachdbfilename=|DataDirectory|\\ERP.mdf";
```

# 2. Microsoft SQL Server Database

Microsoft offers various editions of SQL Server offering different functionalities to users based upon their needs.

> Note: the links below are provided for further information of SQL Server editions: https://docs.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2017?view=sql-server-2017

In this book, I decided to use Microsoft® SQL Server® 2017 Express edition, because it is a powerful and reliable free data management system that delivers a rich and reliable data store for lightweight Web Sites and desktop applications.

# 2.1. Installation and Configuration

To install SQL Server, you need to download it from the Microsoft.com website via the following link https://www.microsoft.com/en-us/sql-server/sql-server-downloads