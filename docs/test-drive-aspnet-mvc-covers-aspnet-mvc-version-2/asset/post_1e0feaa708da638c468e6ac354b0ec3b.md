
The birthplace of a controller is the DefaultControllerFactory, which implements the IControllerFactory interface. The factory knows what type of controller to create using the RouteData class, which was set when the UrlRoutingModule ran earlier. For example, http://localhost/Todo parses Todo to create a new instance of type TodoController.

This factory interface allows us to extend how controllers are built; this extensibility helps us implement dependency injection. We'll cover this topic in Section 9.2, Using Inversion of Control with the IControllerFactory, on page 192 when we use MVCContrib to inject the database layer into controllers.

The term Inversion of Control (IoC) is mentioned a lot these days; it has become synonymous with dependency injection. We pass the behavior to the constructor, effectively "injecting" it into the object, as in new SomeController(DatabaseConnector connector). The actual logic for the database is injected into SomeController. This helps us test each class separately.

Let's look at how action filters help add a user login to our application.

## 5.2 Logging In

We will apply some of this theory back into our code. Every web application has a login page, unless you have a central authorization service such as Active Directory handling that for you. For GetOrganized, we don't want other users to access our thoughts and to-do lists (like our boss finding out we are planning on asking for a well-deserved raise). For these next few features, we'll work with action filters as well as the standard Microsoft Membership API to implement the feature of logging in.

### Out-of-the-Box Authentication

MVC gives us rudimentary security installed by default in the AccountController. We can administer all this from the ASP.NET Web Site Administration Tool. We'll set up our database so that we can save user information permanently, and we'll also learn how to use the action filter [Authorize] to prompt users to log in on secured pages.

![](img/320cd084e0bdaf97366e27906718bb67_89_0.png)

Figure 5.2: Right-clicking Data Connections will allow you to create a new database.

### Set Up SQL Server for the Membership Provider

We're going to take a small detour from working with controllers to get our database set up. This isn't an MVC-specific requirement, but it is a feature of ASP.NET that takes only a few steps to configure.

If you've installed SQL Server Express, the MVC framework creates a database that stores user credentials as well as roles and groups. Simply rename the database file from aspnetdb.mdf to GetOrganized.mdf.

If you've installed the full version of SQL Server, you'll need to do the extra steps outlined in this section. It's important to cover the next steps even if you have only the Express edition, because most production environments are going to use the Enterprise version of SQL Server. Therefore, you should be aware of how to properly configure your application to work with it.

First we'll need to create a new database called GetOrganized for the application. This is done from either within Visual Studio on the Server Tools tab or through SQL Server Management Studio. In Figure 5.2, we can see how to do this from Visual Studio. This opens a wizard that asks for the SQL Server's name (localhost), authentication type (Windows), and name of the database (GetOrganized).

We also have to modify the Web.config file with the proper connection string.² Here is an excerpt from Web.config where the connection string has been replaced by our new one:

```
<connectionStrings>
    <add name="ApplicationServices"
         connectionString="data source=localhost;
         Initial Catalog=GetOrganized;Integrated Security=SSPI;"
         providerName="System.Data.SqlClient"/>
</connectionStrings>
```

The parts of the connection string that are more important to note are the data source and Initial Catalog. The data source is the network location of SQL Server, in this case localhost. The Initial Catalog is the name of the database, and we've set it to GetOrganized. Next, we need to generate the tables and (yuck!) stored procedures necessary to have the membership API to work. In Section 11.1, Customizing the ASP.NET Membership Provider, on page 234, we'll work through replacing those stored procedures using NHibernate.

Test-driven developers' biggest complaint about stored procedures is that they impair testing because business logic ends up in the data layer. It is also hard to test large stored procedures and simulate database-specific features such as triggers. Sometimes, we cannot avoid them because of other restrictions, and they've been used successfully in many projects. However, development will go faster if you use regular SQL queries and commands, because these are much easier to test. Better yet, use a framework like NHibernate, and avoid writing SQL altogether.

If this is the first time you are using SQL Server since it was installed, you'll need to enable a Named Pipes communication configuration. This is because we're using Windows authentication to connect to the database, and this is not allowed over TCP/IP. We use a program called Configuration Manager to do this (see Figure 5.3, on the following page). It is found under the Windows Start menu and SQL Server tab.

Now it's time to fill the database with tables and stored procedures to support logging in, as well as users' roles.

We'll need to use the command-line program aspnet_regsql.exe, so open a command window using the Visual Studio command prompt shortcut.

2. A helpful resource to find the proper connection string is http://www.connectionstrings.com.

![](img/320cd084e0bdaf97366e27906718bb67_91_0.png)

Figure 5.3: Configuring Named Pipes is required for using command-line SQL.

This useful utility can repair ASP.NET, as well as manage the ASP.NET authentication database. There are several options to this command, but we will use only three to get this job done. The -A m adds both the membership (m) and the role (r) schema to the database. The -d GetOrganized specifies the database to use; -E authenticates with the current Windows account.

Setting environment for using Microsoft Visual Studio 2008 x86 tools.

```
C:\Program Files\Microsoft Visual Studio 9.0\VC>
cd C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727

C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727>
aspnet_regsql -A m -d GetOrganized -E
```

- Membership
- RoleManager
- ......
- Finished.

```
C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727>
```

If you're unfamiliar with using the command-line tool, don't worry. We're first going to run a command called cd to change directories to the .NET runtime for the 2.0 version of the framework. This is where aspnet_regsql.exe is located. We then need to execute aspnet_regsql.exe to build the database and stored procedures so that authentication works.

![](img/320cd084e0bdaf97366e27906718bb67_92_0.png)

Figure 5.4: Clicking the globe and hammer icon launches the administration website.

aspnet_regsql.exe has other uses as well, such as fixing up corrupted installations of ASP.NET. If for some reason you installed Visual Studio before you installed Internet Information Services (IIS), this utility can fix that as well.

It is also useful to generate a SQL script that we can run on different environments by replacing the -d option with -sqlexportonly file name.sql.

Once the database is configured properly, fire up the ASP.NET Web Site Administration Tool by clicking the icon in the Solution Explorer in Visual Studio (see Figure 5.4). You will use this site to administrate your ASP.NET MVC application.

After it launches, navigate to the Security tab. This tab is where we administer both users and roles. The site is for more than just managing security, since it allows us to modify other application settings, such as our connection string. However, most of the time it’s just as easy to modify the Web.config file directly.

Remember that any data we modify here is only good for our local database. If we are setting up roles and users for an application, a SQL script is the right place for those items to be stored. This ensures that every database where we install our application is consistent.
