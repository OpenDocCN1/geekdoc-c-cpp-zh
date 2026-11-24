
After executing this statement, we examine the Order Details table on the device to verify that the row is there, as shown in Figure 8.15. When we synchronize again, we use Enterprise Manager to view the row on the server (see Figure 8.16), thus verifying that it was received. This completes the walkthrough of our sample application. During the walkthrough, we subscribed, synchronized, modified data, and resynchronized—the steps that every Merge Replication application must perform. A Merge Replication application requires a small amount of code to subscribe and synchronize because it is drawing on components defined

![](img/bf92d391bea708e23aaa0fb3cdafba5b_462_0.png)

Figure 8.15: Order Detail Row Added for Merge Replication

![](img/bf92d391bea708e23aaa0fb3cdafba5b_462_1.png)

Figure 8.16: Order Detail Row Viewed at the Server

outside the program, mainly the virtual directory configuration and the publication definition. Good planning and design of these outside components is essential for success.

## 8.5 Choosing between Merge Replication and RDA

An important design issue that you have to address when you start to think about using SQL Server CE involves selecting which of the two connectivity solutions to use. If you must work with the much older versions of SQL Server (versions 6.5 and 7.0), the choice is easy: You must use RDA because Merge Replication is not supported. With the current versions, however, you can use either method.

The biggest difference is that Merge Replication lets you specify the relationship between the desktop data and the Windows CE data declaratively, through the definition publications, while RDA requires that you write SQL code to define the data to be transferred. Thus, with Merge Replication, the central data store controls data movement, while RDA allows the Windows CE devices to run the show.

Initially, this might make RDA seem to be the better choice. You just code a SELECT statement, use the `pull` method, and, voilà, SQL Server CE creates a table and transfers the selected data into the table. No need to bother with the administrative effort of setting up replication.

For a simple or “one-time” application, this might be true. But for a major application, Merge Replication probably is the way to go. Merge Replication provides capabilities that are not matched in RDA (e.g., conflict resolution, Ranged Identity columns, and dynamic partitions). These declarative capabilities, which are not built into RDA, are extremely difficult to hand-code into an RDA application. The deeper you go into enterprise application development, the more you need Merge Replication. Although a good replication scenario requires up-front thought, planning, and design, the resulting reduction in code necessary to complete the application makes it worth the effort in the development of full-scale applications.

## 8.6 Using Data Synchronization Services

Another option for data synchronization is to use a Data Synchronization Service. Data Synchronization Services are new to .NET Framework 3.5. They provide more flexibility than Merge Replication, and they do so by shifting much of the development workload from the database administrator to the application developer.

A discussion of Data Synchronization Services could easily fill an entire chapter, perhaps even an entire book. What we will do here is provide some basic background information and then walk through the development of a simple Data Synchronization Service; one that is specific to .NET Compact Framework clients.

### 8.6.1 Understanding Data Synchronization Service Requirements

A Data Synchronization Service is a Web service. Like any Web service, it is accessible via a URL and contains a class of functionality whose methods can be invoked via a Web protocol. The standard for Data Synchronization Services, that is, the interface definition specified by the .NET Framework, mandates only four methods.

- 1. ApplyChanges: Receive all changes that have occurred on the client since the last exchange of data (i.e., since the last synchronization) and apply them on the server.
- 2. GetChanges: Retrieve all changes that have been made by other users on the server since the last synchronization and deliver them to the client.
- 3. GetSchema: Retrieve schema information regarding the tables that participate in the synchronization from the server and deliver it to the client.
- 4. GetServerInfo: Retrieve the name and description of the tables that participate in the synchronization from the server and deliver them to the client.

Normally, the service combines the first two methods in the preceding list into a single method call named Synchronize.

Although few in number, these methods represent an extensive amount of functionality, for implied in ApplyChanges and GetChanges is concurrency conflict detection. That is, the service must work in conjunction with the client application and the server-side data store to detect whether the client is attempting change data that was modified on the server by some other user as it was being modified on the client. Furthermore, the service should give the client a choice between the following.

- The modification of the row does not occur and the client is so notified.
- The modification of the row does occur at the server, regardless of the impact on the changes made by the other user.

The second option is often referred to as “Last updater wins,” but “Forced update” is a more correct phrase.

For a data store to be able to provide concurrency conflict detection, it must be able to track changes. Any data store that is to be used by a Data Synchronization Service must be able to do this. SQL Server CE 3.5 SP1 and SQL Server 2008 have a built-in change tracking capability that was designed with Data Synchronization Services support as a requirement. SQL Server 2005, on the other hand, has no built-in change tracking support. As will become apparent when we develop our sample application later in this chapter, the Configure Data Synchronization Wizard will generate, execute, and store SQL scripts that will add this capability to selected tables of a SQL Server 2005 database.

This is a less than ideal solution. Moving the application’s back-end component to a new server means running the scripts at the new server (and possibly running the undo scripts at the old server). Many of you have probably added some form of change tracking to a SQL Server database in support of an application that you have developed and have encountered similar database maintenance overhead. In our upcoming sample, we will use SQL Server 2005 as our server-side data store. This will allow us to see the Designer-generated SQL code and the impact that it has on the Northwind database.

Interestingly, the change tracking needed for Data Synchronization Services does not require that a before and after image of a modified row be maintained; only that the time and user of the modification be tracked. The image of a deleted row, however, must be maintained in the database. If the client submits, and is determined to force acceptance of, an update of a row that was concurrently deleted at the server, that row first must be undeleted at the server and then the client’s update applied. This can happen only if the deleted row is still available at the server. Rows that have been deleted from one table are normally maintained in a separate table that is referred to as the tombstone version of the original table.

Given this background information, we can begin development of our own Data Synchronization Service and a .NET Compact Framework application that will be a client of that service.

### 8.6.2 Building a Data Synchronization Service

For our Data Synchronization Service we'll implement a very simple example; one that updates some of the Customers of the Northwind database. We develop our service, and its client application, through a specific sequence of steps. Not only is this sequence probably the easiest way to do the development, but it also helps to illustrate the nature of a Data Synchronization Service and its relationship to the .NET Compact Framework client application. Specifically, we will do the following.

- 1. Create a Visual Studio 2008 solution that contains a Windows Communication Foundation (WCF) Service Library project and a Smart Device project. The former will evolve into our Data Synchronization Service; the latter will be our client application.
- 2. Use the Sync Services Designer Wizard to generate code, some of which will be inserted in the service application and some into the client application. Most importantly, the code that is inserted into the client application will talk to two synchronization providers: one that connects to SQL Server CE on the device and one that connects to the server-side data store.
- 3. Modify and complete the service application. Some of the changes we must make, such as specifying the URL, are applicable to any Data Synchronization Service; others, such as the Web binding to be used, will make the service accessible to a mobile device client.
- 4. Once the service definition is complete, turn to our client project and add a Web reference to that service, thus generating proxy code in our client application. This code, also, will need to be modified, mainly because it will contain class definitions that we do not want; class definitions that conflict with definitions that are already in the Framework Class Library.
- 5. Once our client has the correct code for accessing the service, add the core functionality of our application.

A simple diagram of the completed application is shown in Figures 8.34 and 8.35 located near the end of this chapter. Readers are encouraged to view these figures as we proceed through the development of the application.

Let us begin.
