modify any client project we developed in the previous sections, such as either WinClientSQLInsert or WebClientSQLInsert, to use this Web Service project WebServiceOracleInsert. The main modification is to replace the Web Reference with a new Web Reference class, which is our new developed Web Service class WebServiceOracleInsert.

Follow the modification steps below to complete these changes:

+   1. Remove the old Web reference from the Windows-based or Web-based client project. You need to first delete the Web reference object and then you can delete the Web_Reference folder from the current project.
+   2. Add a new Web reference using the Add Web Reference dialog box. Run the target Web Service project first, and then copy the URL from that running Web Service project and paste it to the URL box in the Add Web Reference dialog box in the client project.
+   3. Change the Web reference name for all data components used in the client project.
+   4. Change the names of the base class and derived class located in the Web reference.
+   5. Change the names of all Web methods located in the Web reference.

Two completed client projects, WinClientOracleInsert, which is a Windows based, and WebClientOracleInsert, which is Web-based, can be found at the folder DBProjects\Chapter 9 at the accompanying ftp site (see Chapter 1).

# 9.12 BUILD ASP.NET WEB SERVICE TO UPDATE AND DELETE DATA FOR ORACLE DATABASE

Basically, the procedure to build an ASP.NET Web Service to update and delete data against the SQL Server database is very similar to the procedure to build an ASP.NET Web Service to update and delete data against the Oracle database. The main differences are listed below:

+   1. The connection string defined in the Web configuration file web .config
+   2. The namespaces directories listed at the top of each Web Service page
+   3. The stored procedures used by each Web Service page
+   4. The protocol of the data query string used by each Web Service page
+   5. The nominal names of dynamic parameters for the Parameters collection object

These five distinct points exists between the procedures to build a Web Service to update and delete data in two kinds of databases.

Based on the discussion and analysis we made in Section 9.8 as well as the similarity between the SQL Server and Oracle databases, we can develop our Web Service projects to update and delete data in the Oracle database by modifying some existing Web Service projects we developed in the previous sections. In this section, we concentrate on modifications to a Web Service project WebServiceSQLUpdateDelete and make it our new Web Service project WebServiceOracleUpdateDelete.