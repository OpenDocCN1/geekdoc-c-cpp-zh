database from the internal format of the data in the database. Developers accessing a SQL Server database issue Structured Query Language (SQL) statements to the database management system. SQL provides a high-level description of the data that the developer wants to retrieve but does not indicate exactly how the database management system should retrieve this data. These details are controlled by the database management system itself. Consequently, an application that invokes SQL statements does not care how the database management system physically stores or retrieves data. The format used by the database management system can change (for example, if a new version is released) without the application developer needing to modify the SQL statements used by the application.

LINQ provides syntax and semantics very reminiscent of SQL, and with many of the same advantages. You can change the underlying structure of the data being queried without needing to change the code that actually performs the queries. You should be aware that although LINQ looks similar to SQL, it is far more flexible and can handle a wider variety of logical data structures. For example, LINQ can handle data organized hierarchically, such as that found in an XML document. However, this chapter concentrates on using LINQ in a relational manner.

# # Using LINQ in a C# Application

Perhaps the easiest way to explain how to use the C# features that support LINQ is to work through some simple examples based on the following sets of customer and address information:

**Customer Information**

| CustomerID | FirstName | LastName | CompanyName |
| :--- | :--- | :--- | :--- |
| 1 | Orlando | Gee | A Bike Store |
| 2 | Keith | Harris | Bike World |
| 3 | Donna | Carreras | A Bike Store |
| 4 | Janet | Gates | Fitness Hotel |
| 5 | Lucy | Harrington | Grand Industries |
| 6 | David | Liu | Bike World |
| 7 | Donald | Blanton | Grand Industries |
| 8 | Jackie | Blackwell | Fitness Hotel |
| 9 | Elsa | Leavitt | Grand Industries |
| 10 | Eric | Lang | Distant Inn |