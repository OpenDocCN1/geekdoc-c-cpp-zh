+   4. The protocol of the data query string used by each Web Service page

+   5. The nominal names of dynamic parameters for the Parameters collection object

These five distinct points exist between the procedures to build a Web Service to access two kinds of database. Let's give a little more detailed discussion for these issues.

First, when connecting to a different database, the connection string is obviously different, which includes the protocol and security issues in that connection string. Refer to Section 5.19.1 in Chapter 5 to get a clear picture for the difference that exists in the connection strings between these two kinds of databases.

Second, as we know, ADO.NET provides different Data Providers to support users to access the different databases, and these Data Providers are database dependent, which means that different Data Providers are needed to access the different databases. For the Oracle database, ADO.NET provides the namespace System.Data.OracleClient that contains all necessary data components to access and manipulate data stored in an Oracle database. In other words, to use matched data components provided by ADO.NET to access an Oracle database, one must use the associated namespace to access those data components.

Third, the prototype and structure of a stored procedure are different for the different databases. To call a stored procedure to perform a data action against an SQL Server database is totally different from calling a stored procedure to perform the similar data action against an Oracle database.

For differences 4 and 5 listed above, it is clear that the format of a query string is different when calling the different databases. Also the nominal name of the dynamic parameter is distinguished when it is used for the different databases.

Based on the above discussion and analysis as well as the similarity between the SQL Server and Oracle databases, we try to develop our Web Service projects to access the Oracle database by modifying some existing Web Service projects in the following sections. In this section, we concentrate on the modifications to the Web Service project WebServiceSQLSelect and make it our new Web Service project WebServiceOracleSelect.

# 9.8.1 Build Web Service Project WebServiceOracleSelect

In this section, we try to modify an existing Web Service project WebServiceSQLSelect to make it our new Web Service project WebServiceOracleSelect, and allow it to access the Oracle database to perform the data selection queries.

Open Windows Explorer and create a new folder Chapter 9 under the root directory if you have not done that, and then open Internet Explorer and browse to our desired source Web Service project WebServiceSQLSelect located at the folder DBProjects\Chapter 9 at the accompanying ftp site (see Chapter 1). Copy and paste this folder into our new folder Chapter 9. Rename it WebServiceOracleSelect. Perform the following modifications to this project:

+   1. Change the main Web Service page from WebServiceSQLSelect.asmx to WebServiceOracleSelect.asmx.

+   2. Open the App_Code folder and change the name of our base class file from SQLSelectBase.cs to OracleSelectBase.cs.