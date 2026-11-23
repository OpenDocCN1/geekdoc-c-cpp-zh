+   • Concurrency is handled differently.
+     – SQL Server provides concurrency protection.
+     – SQL Server CE does not provide concurrency protection.

+   • More things can go wrong in SQL Server.
+     – The need for a remote connection, the granularity of user access security, and the server-side data integrity capabilities all increase the possibility that your application’s request can fail and an exception will be raised. (This is a client-side judgment. From SQL Server’s point of view, access security and data integrity constraints don’t cause things to go wrong, they prevent things from going wrong.)

Despite the major differences between the two products, accessing each from your application is remarkably similar. We hope this emerges from the upcoming discussion of the subject.

We begin with connecting to the database. We use the same sample applications we used when discussing SQL Server CE programming in the previous section of this chapter; we merely change them to access SQL Server’s Northwind database, the sample database that is created whenever SQL Server is installed.

Once we have set an assembly reference to the System.Data.SqlClient.dll module and optionally added the matching using statement shown here, we are ready to create a connection object and open a connection to a SQL Server database:

```
using System.Data.SqlClient;
```

# 6.4.1 Connecting to SQL Server

We use essentially the same connection class to connect to a SQL Server database as we used to connect to a SQL Server CE database, although the connection classes reside in different namespaces and have slightly different names. (In SQL Server CE, we connect using the SqlCeConnection4 class, whereas with SQL Server we use the SqlConnection5 class.) But both classes adhere to the same Microsoft specification for provider-specific classes, so the PMEs are the same.

The code shown in Listing 6.11 is the code for the DataReader application that we originally wrote for SQL Server CE and have now modified

+   4. Fully qualified name: System.Data.SqlServerCe.SqlCeConnection.
+   5. Fully qualified name: System.Data.SqlClient.SqlConnection.