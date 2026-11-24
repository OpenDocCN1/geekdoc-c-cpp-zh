
When we run the application, we set a break point at the last line of code shown in Listing 7.16. When the application enters break mode, we use the XML visualizer to look into docLateOrders and see the results, as shown in Figure 7.12.

Of all the features provided by LINQ to XML, the one that is illustrated in Listing 7.16 is the most beneficial and the greatest leap forward. No matter what application data must be exported, and no matter what XML format it must be in, you can provide it. And that is a nice capability indeed.

So, given the list of features mentioned in Table 7.1 plus the new features that we just covered, which ones should you focus on? Which ones are you most likely to use in your application? Our recommendation is this: If the XML that your application will be sending and receiving is of a known and unchanging syntax, use XML serialization and, if helpful, the supporting tools, such as XSD.EXE. If the schema of the data is unknown or unpredictable at design time, or if the subset of data that will be used cannot be determined until runtime, use LINQ to XML and LINQ to Objects. One way or the other, your application will be able to send, receive, and persist the XML data that other applications provide or require.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_421_0.png)

### FIGURE 7.12: XML Generated from LINQ to Objects Query

## 7.4 Conclusion

In this chapter, we looked at LINQ to Datasets, LINQ to Objects, and LINQ to XML, but really we looked at LINQ for the Compact Framework application. We saw how LINQ provides for the manipulation of collections, including filtering, ordering, transforming, merging, and aggregating objects. We saw its benefit in preparing data for data binding, generating property values on the fly, searching for objects whose state has changed, transforming collections in preparation for serialization, and handling application data as XML. LINQ, like the collections that it works on, is everywhere in .NET. Taking advantage of LINQ can help you produce the maximum amount of application functionality from the minimum amount of code.

## Synchronizing Mobile Data

In Chapter 6, ADO.NET Programming, we covered managing and displaying data on a Windows CE device using ADO.NET and SQL Server CE. In this chapter, we expand outward to retrieve that data from a desktop SQL Server and post it back to the desktop after it has been modified on the device.

THREE THINGS MAKE UP THE CORE of a typical SQL Server CE application scenario: a Windows CE device, some data to be stored, and a user who is most likely—though not necessarily—mobile. While scaled down from its desktop and server counterparts, SQL Server CE supports a very capable database engine that can easily support a single stand-alone database.

In addition, the SQL Server CE database engine has built-in support for sharing data between a locally stored database and a remote SQL Server database. This support, and how you can use it to move data between a SQL Server CE database and a SQL Server database, is the subject of this chapter.

By itself, SQL Server CE is a single-user database engine. But it can participate in schemes to share a central database with other users through support of the server-side database engine, SQL Server. For example, a company might equip each member of its sales force with a Windows CE device. When a salesperson is visiting customers, a SQL Server CE database could operate as a stand-alone database engine. When a salesperson comes back to the office (or dials into the central system via modem or remote Internet connection) the device-based database can share updates with the central database while also receiving updates back from the central server.

- 1. Some material in this chapter first appeared in an article we wrote, “SQL Server CE: New Version Lets You Store and Update Data on Handheld Devices,” MSDN Magazine 16(6): June 2001; available at http://msdn.microsoft.com/msdnmag in the Back Issue Archive. Reprinted with permission of MSDN Magazine.

In this chapter, we look at synchronizing mobile data in general and at three specific solutions available to .NET Compact Framework applications: Remote Data Access (RDA), Merge Replication, and Data Synchronization Services. The first two of these solutions, RDA and Merge Replication, synchronize SQL Server CE data with SQL Server data only, while Synchronization Services are more flexible, allowing for a wider variety of server-side data stores.

Applications that connect to a server, retrieve data, disconnect, modify data locally, reconnect, and synchronize the modifications made at the device and at the server are often referred to as Occasionally Connected Applications (OCAs). Two elements are central to these types of applications: a central data store maintained external to the device and a transport mechanism for moving the data between the Windows CE device and the central data store.

Regardless of which of the three synchronization solutions that are covered in this chapter is used, the connection between SQL Server CE and the desktop SQL Server is established using Internet-standard protocols. The server side of the connection requires that you configure a Web site and install whatever additional components are necessary for the solution that you choose. Those components send and receive data via HTTP, translate that data into SQL Server commands, connect to the SQL Server, submit the commands, and return the results to SQL Server CE on the device.

The device side of the connection can be established using any of several methods, provided that the end result is a TCP/IP connection to the Web site that hosts the connection to the central database. For example, a device could be connected to a desktop system using ActiveSync 4.5, which has built-in support for providing network access to a connected device. A device can also connect to a server using a dedicated wired or wireless network card. A connection can be accomplished using a modem for servers that are visible through the Internet or a modem with a virtual private network (VPN) connection for servers that are protected behind a network firewall.

## Terminology: SQL Server CE and SQL Server

For the remainder of this chapter, we use “SQL Server CE” to designate SQL Server Windows CE Edition. Unless otherwise noted, we use “SQL Server” to refer to the versions of SQL Server that run on the Windows desktop and server operating systems. (Older versions of SQL Server, versions 6.5 and 7.0, have some limitations when interfacing with devices. We will mention these limitations as we encounter them in this chapter.)

## 8.1 Understanding SQL Server CE Synchronization

All synchronization solutions share common characteristics and problems. It is worth thinking about these for a moment for their very universality influences your development environment and your code. They show up in questions that wizards will ask you, in generated code, and in the code you write yourself. These characteristics are as follows.

- 1. Changes to data must be tracked at both the device and the server.
- 2. Changes to data will be made one row at a time. Multiple changes may be submitted within one batch and they may be applied within one transaction, but there will be one SQL statement for each row being modified.
- 3. A corollary of statement 2: Every table must have a key, be it the primary key specified by the database designer or some other key, such as a GUID column added by Merge Replication setup.
- 4. Normally, a subset of server data, not the entire set of server data, is maintained at the application.
- 5. A corollary of statement 4: Data synchronization statements can fail, even if your database design and application logic are sound. See Table 8.3 for some reasons and examples.
- 6. Data on the device is unprotected on the server while it resides on the device; that is, other applications can alter the server-side version of a row that is concurrently being modified on the device.
- 7. A corollary of statement 6: Data synchronization statements can fail, even if your database design and application logic are sound. See Table 8.4 for reasons.
