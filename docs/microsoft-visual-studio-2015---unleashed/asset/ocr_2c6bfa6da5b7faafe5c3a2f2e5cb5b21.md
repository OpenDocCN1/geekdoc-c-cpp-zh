# LISTING 17.6 The Data Context Class

Click here to view code image

```
using System;
using Microsoft.Data.Entity;

namespace AspNet5AppSample.Models
{
    public class CustomerDbContext : DbContext
    {
        public DbSet<Customer> Customers { get; set; }
    }
}
```

# Connecting to the Database

Of course, we need a database with which to work. EF7 supports working with an existing database or using the tools to create one based on your model. In past versions of the Entity Framework, you could simply run your application; if EF did not find the database, it automatically created one for you. However, this database generation at project runtime was problematic and difficult to keep in sync beyond the initial database generation. EF7 addresses these issues. You no longer get a database just by running some code. Instead, you can use console commands to generate a database migration script based on your model. You can then execute that script to create your database. These migration scripts are code files stored in the Migrations folder of an ASP.NET MVC project. You can use these files to keep your database and model in sync during development and deployments.

To get started, we will define a connection string for working with the database. There are many places we can put the database connection. For this example, we will use the config.json file for storing a database connection string for our project. The following walks you through the process:

+   1. Open the config.json file from Solution Explorer. Notice there is already a Data group with a DefaultConnection item. This was created by the template for working with the ASP.NET user profile and membership services.

In the example, however, we plan to store membership data and application data in the same database. Therefore, edit the connection in the file to point at a new database named AspNet5Unleashed. (Database=AspNet5Unleashed). We will generate this database in a moment.

Note that you may also have to change your server name in the connection string depending on your installation. To get your server name, open SQL Server Object Explorer in Visual Studio (View, SQL Server Object Explorer). Your local database server should show in the tree (along with its name).

You can also right-click the server and choose Properties. Here you can find the “Connection string” property to use as a guide. For example, you can use the first section, Data Source=