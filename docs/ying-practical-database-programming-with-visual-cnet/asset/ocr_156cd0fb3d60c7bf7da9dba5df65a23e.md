During the process of creating relationships between tables, sometimes an error message may be displayed to indicate that some of tables are used by other users and are not locked to allow you to perform this relationship creation. In that case, just save your current result, close your database, and exit the Access. This error will be solved when you restart Access and open your database again. The reason for that is because some tables are considered to be used by you when you finished creating those tables and continue to perform the creating of the relationships between them.

![](bbox=[0.195, 0.295, 0.905, 0.645])

Figure 2.21 Completed relationships for tables.

# ## 2.10 CREATE MICROSOFT SQL SERVER 2005 SAMPLE DATABASE

After you finished the installation of SQL Server Management Studio Express (refer to Appendix B), you can begin to use it to connect to the server and build your database. To start, go to **Start|All Programs|Microsoft SQL Server 2005** and select **SQL Server Management Studio Express**. A connection dialog is opened as shown in Figure 2.22. Your computer name followed by your server name should be displayed in the Server name: box. In this case, it is YBAI\SQLXPRESS55. The Windows NT default security engine is used by selecting the **Windows Authentication** method from the Authentication box. The User name box contains the name you entered when you registered your computer. Click on the **Connect** button to connect your client to your server.