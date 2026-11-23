# Using the Microsoft Stack

The .NET platform has a variety of technologies enabling the easy creation of consumable web services. This section walks through creating a database and sample data for the services to operate on. The rest of the section shows how to create the service in three .NET technologies: WCF, OData, and MVC.

# Creating the Datastore

The WCF, OData, and MVC walkthroughs later in this section all assume the database script from this section has been executed.

The example services will expose a simple data model consisting of two tables: Leagues and DerbyNames. Some of the Gravity Works staff are Roller Derby fans. They noticed the players had interesting names and decided their information (which is publicly available) would make a good example service.

| DerbyNames | Leagues |
| :--- | :--- |
| DerbyNameId | LeagueId |
| Name | LeagueName |
| Number | URL |
| DatedAdded | StateProvince |
| League | CountryCode |

Figure 3-1 shows a database diagram of the tables the script will create.

Open SQL Server Management Studio 2008 and connect to the local SQL Server instance running on the machine. Open a new query window and run the SQL-Server-Create-Derby-Database.sql (full SQL script can be found within the download section for this book at http://www.wrox.com) to create the tables and insert the data used for the rest of the walkthroughs.

FIGURE 3-1: Database diagram

After running the script, SQL Server Management Studio will display “Query Executed Successfully.” The walkthroughs in this section use this database to retrieve data.

# Using Windows Communication Foundation

Windows Communication Foundation (WCF) is a .NET Framework library designed for developers to create communication endpoints for software. Web services are software communication endpoints, so on the surface WCF seems like an ideal choice for creating consumable web services. Unfortunately, WCF is designed for a broad number of communication scenarios, and this broad set of capabilities introduces a lot of complexity that is not necessary for web services. For example, WCF supports reliable sessions, transactions, TCP, named pipes, Microsoft Message Queuing, activity tracing, and Windows Management Instrumentation.

This walkthrough assumes the following software is installed:

+   > ASP.NET 4.0
+   > Visual Studio 2010
+   > IIS 7.5
+   > Microsoft SQL Server 2008 R2