
configuration file that describes the specific feature. By default, if a preferred provider is not specified, the first item in the collection is considered the default.

The default profile provider is named AspNetSqlProfileProvider and uses SQL Server Express for data storage. Providers are registered in the `<providers>` section of the configuration file under the main node `<profile>`, as shown here:

```xml
<profile>
    <providers>
        <add name="AspNetSqlProfileProvider"
             connectionStringName="LocalSqlServer" applicationName=""
             type="System.Web.Profile.SqlProfileProvider" />
    </providers>
</profile>
```

The `<add>` nodes within the `<providers>` section list all the currently registered providers. The previous code is an excerpt from the `machine.config` file. Attributes such as `name` and `type` are common to all types of providers. Other properties are part of the provider's specific configuration mechanism. Tightly connected with this custom interface is the set of extra properties—in this case, `connectionStringName` and `description`. The `description` attribute is simply text that describes what the provider does.

The `connectionStringName` attribute defines the information needed to set up a connection with the underlying database engine of choice. However, instead of being a plain connection string, the attribute contains the name of a previously registered connection string. For example, `LocalSqlServer` is certainly not the connection string to use for a local or remote connection to an instance of SQL Server. Instead, it is the name of an entry in the new `<connectionStrings>` section of the configuration file. That entry contains any concrete information needed to connect to the database.

The `LocalSqlServer` connection string placeholder is defined in `machine.config` as follows:

```xml
<connectionStrings>
    <add name="LocalSqlServer"
         connectionString="data source=.\\SQLEXPRESS;
         Integrated Security=SSPI;
         AttachDBFilename=|DataDirectory|aspnetdb.mdf;
         User Instance=true"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

As you can see, the connection string refers to an instance of SQL Server named SQLEXPRESS and attaches to the aspnetdb.mdf database located in the application's data directory—the App_Data folder.

## Structure of AspNetDb.mdf

As a developer, you don't need to know much about the layout of the table and the logic that governs it; instead, you're responsible for ensuring that any needed infrastructure is created. To do so, you use the Build|ASP.NET Configuration menu item in Visual Studio to start the ASP.NET site administration tool. A view of the tables in the database is shown in Figure 7-8.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_324_0.png)

FIGURE 7-8 A view of the interior of the AspNetDb database and the profile table.

Note that the AspNetDb database isn't specific to the personalization infrastructure. As you can see in the figure, it groups all provider-related tables, including those for membership, roles, and users. The internal structure of each database is specific to the mission of the underlying provider.

## Custom Profile Providers

The SQL Server profile provider is good at building new applications and is useful for profile data that is inherently tabular. In many cases, though, you won't start an ASP.NET application from scratch, but you will instead migrate an existing application. You often already have data to integrate with the ASP.NET profile layer. If this data doesn't get along with the rational model, or if it is already stored in a storage medium other than SQL Server, you can write a custom profile provider. An old but still helpful link is the following: http://msdn.microsoft.com/msdnmag/issues/07/03/ASPNET2/default.aspx.

Profile providers push the idea that existing data stores can be integrated with the personalization engine using a thin layer of code. This layer of code abstracts the physical characteristics of the data store and exposes its content through a common set of methods and properties. A custom personalization provider is a class that inherits `ProfileProvider`.

Finally, note that a custom provider doesn't necessarily have to be bound to all profile properties. You can also use the default provider for some properties and a custom provider for others. Here's how you specify the provider for a property using the declarative approach:

```xml
<properties>
  <add name="BackColor" type="string" provider="MyProvider" />
  ...
</properties>
```

In the preceding code, the `BackColor` property is read and written through the `MyProvider` provider. If you are in WAP, instead, and wrote your profile wrapper class, you resort to the `ProfileProvider` attribute:

```csharp
[ProfileProvider("MyProvider")]
public String BackColor
{
    get { ... }
    set { ... }
}
```

Obviously, the provider name must correspond to one of the entries in the `<providers>` section.

## Page Localization

The whole theme of localization is nothing new in the .NET Framework, and ASP.NET is no exception. You have had tools to write culture-specific pages since the very first version of ASP.NET. In addition, these tools didn't change significantly with the stream of versions, and today they form a rather stable API.

Localization is not a hard feature to build and doesn't touch any staggering peaks of technical difficulty. A successfully localizable application just requires planning, development care, and constant small-scale refactoring. Frankly, localization is not for just any (Web) application either. In this regard, I consider localization as an all-or-nothing feature of a Web project: either localization is a requirement or it is not. If it is a requirement, every little piece of UI (text, layout, CSS, script, and images) must be architected and implemented to be easily replaceable and configurable. Otherwise, I just don't care about localization and stuff literals in the page layouts.

Considering localization from the perspective of an entire application with a not-so-short expectation of life, there are three aspects of it that need to be addressed: how to make resources localizable, how to add support for a new culture, and how to use (or whether to use) databases as a storage place for localized information. Let's review the techniques that allow you to keep resources easily localizable.

## Making Resources Localizable

A localizable ASP.NET Web Form uses resources instead of hard-coded text to flesh out the user interface. In this context, a resource is meant to be an item of stored text associated with a public name and typically compiled into its own assembly. A resource assembly is a standard class library that contains one or more RESX files. A RESX file is an XML document that contains resource names and content. Visual Studio provides a typical dialog box to add such a new item to the project. (See Figure 7-9.)

![](img/d5885b58b7e505fdf2c39c12f41dce6f_326_0.png)

FIGURE 7-9 Adding a new resource item to the ASP.NET project.

You always use the resource name to refer to its content from within application pages. After a resource assembly is linked to the application, the ASP.NET runtime selects the correct value at run time according to the user’s language and culture.

> **Note** Instead of creating and maintaining a resource assembly, you can simply create an App_GlobalResources folder under the site root and place there any resource RESX files you might need. Such files are compiled into resource assemblies on demand care of the ASP.NET runtime. A possible drawback is that the RESX files are deployed as source code to the site.

### Global and Local Resources

The ASP.NET documentation distinguishes between global and local resources. Global resources are available to any pages in the application; local resources, instead, are specific to a single page or the pages located in a given directory hierarchy. In terms of syntax, global and local resources are the same thing—a RESX file. Local resources must be deployed to an App_LocalResources folder. You can have only one global resource folder in a site; instead, you can have multiple local resource folders, one for each section of the site you want to
