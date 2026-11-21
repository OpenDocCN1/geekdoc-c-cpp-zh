```
Page poster = this.PreviousPage;
```

Then you can find any control from the previous page and read its state:

```
Label posterLabel = poster.findControl("myLabel");
```

```
string lbl = posterLabel.Text;
```

This cross-page post back feature also solves the problem of posting a Form to multiple pages, because each control, in theory, can point to different post back URL.

# Can we post and access view state in another application?

You can post back to any page and pages in another application, too. But if you are posting pages to another application, the PreviousPage property will return null. This is a significant restriction, as it means that if you want to use the view state, you are confined, for example, posting to pages in the same virtual directory. Even so, this is a highly acceptable addition to the functionality of ASP.NET.

# What is SQL Cache Dependency in ASP.NET 2.0?

SQL cache dependencies is a new feature in ASP.NET 2.0 which can automatically invalidate a cached data object (such as a Dataset) when the related data is modified in the database. So for instance if you have a dataset which is tied up to a database tables any changes in the database table will invalidate the cached data object which can be a dataset or a data source.

# How do we enable SQL Cache Dependency in ASP.NET 2.0?

Below are the broader steps to enable a SQL Cache Dependency :

+   Enable notifications for the database.

+   Enable notifications for individual tables.

+   Enable ASP.NET polling using “web.config” file

+   Finally use the Cache dependency object in your ASP.NET code

Enable notifications for the database.

Before you can use SQL Server cache invalidation, you need to enable notifications for the database. This task is performed with the aspnet_regsql.exe command-line utility, which is located in the c:\WinDir\Microsoft.NET\Framework\[Version] directory.

```
aspnet_regsql -ed -E -d Northwind
```

+   -ed : command-line switch

+   -E: Use trusted connection

+   -S - Specify server name it other than the current computer you are working on

+   -d: Database Name

So now let's try to understand what happens in the database because of “aspnet_regsql.exe”. After we execute the “aspnet_regsql -ed -E -d Northwind” command you will see one new table and four new stored procedures created.