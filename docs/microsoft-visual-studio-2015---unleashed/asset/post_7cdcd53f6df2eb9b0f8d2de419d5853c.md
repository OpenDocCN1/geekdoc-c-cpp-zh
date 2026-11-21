
(\localdb)\\ProjectsV12; to get the server name, (\localdb)\\ProjectsV12 and update the default connection string to Server=(\localdb)\\ProjectsV12;. When complete, your connection string should look similar to the one shown at the top of Figure 17.20.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_784_0.png)

FIGURE 17.20 Create a database connection string inside config.json.

- 2. Now open Startup.cs from Solution Explorer. Recall that this is where you configure the ASP.NET request pipeline. Navigate to the ConfigureServices method. You should see a call to services.AddEntityFramework(). There are methods on this object that use dependency injection to add additional dependent services at runtime. Use this call to add registration for the CustomerDbContext instance as shown here.

Click here to view code image

```
services.AddEntityFramework()
    .AddSqlServer()
    .AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(Configuration
        ["Data:DefaultConnection:ConnectionString"]))
    .AddDbContext<CustomerDbContext>(options =>
        options.UseSqlServer(Configuration
        ["Data:DefaultConnection:ConnectionString"]));
```

## Creating the Database Using EF7 Migrations

Now that you have defined a connection to the database, you need to actually create the database. You can do so manually using SQL Server Object Explorer. You can also use the EF7 migration commands in Visual Studio to generate your database from your model. You will see an example of both scenarios. Some developers like to use the SQL tools and create the database manually. Others prefer to keep their database in synch with their models using tools.

Let's start by looking at how you would automate database schema updates using EF migration. To do so, you will use commands that are part of the EntityFramework.Commands package installed by the default template. You can see this package in the References folder in Solution Explorer and in project.json. In the latter, these commands get mapped to the ef variable. You will use this in the command window to generate a migration file and execute it.

The Commands package makes working with data migrations (object to entity mapping) easier. However, this NuGet package is optional; you do not need to use it. In addition, there is no need to deploy it once you are done doing development. Instead, you can set the package as a dev-time dependency.

Visual Studio also includes tools called the DNVM (.NET Version Manager) and DNU (.NET Development Utility). These are command-line tools that uses the EntityFramework.Commands package to help you generate code for a migration based on your model. The following walks you through creating the database from your models using commands from these tools:

### Note

The EF7 code was in beta (beta 4) at the time of writing. In addition, the supporting tools were also in development. This section walks you through what was available at the time of writing: the command line approach to creating and applying a migration based on your model. However, it is possible the tooling will also be integrated directly into the Visual Studio IDE. That said, this command line approach should still operate as outlined.

- 1. Open the Developer Command Prompt for VS2015 (Windows Start, Developer Command Prompt for VS 2015). This opens a command window setup to work with Visual Studio command line tools.

- 2. To get started, you need to change the active directory in the command prompt to folder that contains your project.json file. In our example, you use the cd command to navigate to the project folder. You then use the following to get to the folder containing project.json:

```
cd .\src\aspnet5appSample
```

- 3. Next, you need to use DNVM to add a .NET runtime for use by the command window. You can do so using the use command. To see a list of available runtimes, type dnvm list. To bind a runtime to the path, use the following command at the prompt (where your version number matches that found in the dnvm list):

```
dnvm use 1.0.0-beta4 coreclr
```

- 4. You may also have to use the DNU to restore NuGet packages before continuing. You can do so using the following command:

```
dnu restore
```

- 5. You are now ready to execute a command to create an EF7 migration. You do so using the DNX tool and the ef command. The ef command is defined inside project.json under Commands. The point to EntityFramework.Commands. The first step is to generate migration code based on your data context object. The following command does so. You can see that we name the migration InitialSchema; the migration class will contain this name. We also explicitly indicate which class (CustomerDbContext) we want to use as a basis for the generated migration code (as there may be more than one in your project).

Click here to view code image

```
dnx . ef migration add InitialSchema -c
CustomerDbContext
```

- 6. Upon success, return to Visual Studio and navigate to the Migrations folder for your project. You should now have two new files in the folder: one that ends with the name, _InitialSchema.cs; and another with the name, CustomerDbContextModelSnapshot.cs.

- 7. The DNX tool will use these classes to apply this migration to your database. The database connection will be gleaned from your project file, config.json. Enter the following apply command inside the command window.

Click here to view code image

```
dnx . ef migration apply -c CustomerDbContext
```

You can now return to Visual Studio and open the database (View, SQL Server Object Explorer). You may have to use the refresh button on the tool pane window. You should then see the AspNet5Unleashed database and the dbo.Customer table.

This EF7 migration method can be used to keep your model and database in synch. As you make changes to the model, you can use the commands discussed here to create migration scripts. You can then apply these scripts as required to various environments in order to deploy your database changes.

## Creating the Database Manually

Some developers prefer to create the database manually using script or the tools themselves to generate script. Visual Studio and EF7 support this scenario. The following walks you through creating the database manually using Visual Studio:

- 1. Open SQL Server Object Explorer from the View menu; navigate to your database and the Databases folder. Right-click the Databases folder and choose Add New Database. Name the database AspNet5Unleashed.

- 2. Expand the node that represents your newly created database. Navigate to the Tables folder and right-click it. Select Add New Table.

- 3. Use the table designer to create fields for the Customers table. Use the T-SQL script editor to change the name of the table to Customer (singular).

Figure 17.21 shows an example of what your table should look like.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_787_0.png)

FIGURE 17.21 Use the database tools to create the AspNet5Unleashed database and the Customer table.

- 4. Right-click the Id property and choose Properties. Set this primary key as an Identity column with an Identity Seed of 1 and an Identity Increment of 1. See the right side of Figure 17.21 as an example.

- 5. Click the Update button on the table designer to update the database. This brings up the Preview Database Updates dialog. If all looks right, click the Update Database button to submit your changes. You should see the changes as they are being made inside the Data Tools Operations window. Note that Visual Studio will ask you if you want to save the .sql script file. This is not necessary for most workflows as you can always regenerate this if necessary.

You should now have a database, a data context class, and a class that represents your data model. Entity Framework should also now be configured to connect to and work with your database. The next step is to write a controller for handling requests for customer data and views.

## Developing Controllers

An ASP.NET 5 MVC controller handles user requests to your site. Recall that the routing engine uses the URL convention to route a request to your controller and on to a method on that controller. For example, a request for ./customer/edit/5 will, by default, route to your CustomerController.Edit(id) method; the value 5 will be passed as the id parameter.

The controller method is then responsible for connecting the request to your model and returning the appropriate view result. The Edit(id) method, for example, will likely use a DbContext (created in the prior section) to find a specific customer from the database.
