+   4. In Solution Explorer, double-click the ContactsDataSet added earlier to open the designer and drag the newly created table onto the surface (see Figure 12-4).

+   5. Open the Data Sources window in Visual Studio by clicking the Data Sources tab. You should see the ContactsDataSet, with the Contacts table. Drag the Contacts table onto the form to create a DataGridView control and a navigator (see Figure 12-5). You should now be able to run the application and add some data.

+   6. If you look at the contents of the Contacts.sdf file, you may be dismayed, as no data is visible. This is because it is not the database actually being written to. If you look in the /bin/debug folder for the application, you will see the actual database, which contains the data added (see Figure 12-6).

![](bbox=[0.656, 0.083, 0.883, 0.263])

![](bbox=[0.106, 0.323, 0.433, 0.556])

![](bbox=[0.473, 0.323, 0.653, 0.556])

# Synchronizing Data

As mentioned earlier, although you can use SQL Server Compact as a standalone database, it really shines when it is used in combination with a remote database and synchronization. Synchronization enables you to reduce the network traffic required when querying the database, while still keeping your application data in sync. It may be one-way synchronization, pulling the most recent server changes down to the client, or it may be bidirectional, keeping both client and server synchronized. The best choice depends on the situation. You would want to use synchronization in your applications in a number of scenarios:

+   Remote data mirror applications — These applications use the local database only as a local copy of the master database, likely as a subset of data. In this scenario, shown in Figure 12-7, data flows only one way, from the server database to the client. Most commonly, this would be product information, news, or customer data that the clients would read but not change.

![](bbox=[0.506, 0.623, 0.883, 0.942])