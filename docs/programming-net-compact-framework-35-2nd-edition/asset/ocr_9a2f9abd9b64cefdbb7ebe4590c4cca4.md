# Synchronizing Mobile Data

In Chapter 6, ADO.NET Programming, we covered managing and displaying data on a Windows CE device using ADO.NET and SQL Server CE. In this chapter, we expand outward to retrieve that data from a desktop SQL Server and post it back to the desktop after it has been modified on the device.

THREE THINGS MAKE UP THE CORE of a typical SQL Server CE application scenario: a Windows CE device, some data to be stored, and a user who is most likely—though not necessarily—mobile. While scaled down from its desktop and server counterparts, SQL Server CE supports a very capable database engine that can easily support a single stand-alone database.

In addition, the SQL Server CE database engine has built-in support for sharing data between a locally stored database and a remote SQL Server database. This support, and how you can use it to move data between a SQL Server CE database and a SQL Server database, is the subject of this chapter.

By itself, SQL Server CE is a single-user database engine. But it can participate in schemes to share a central database with other users through support of the server-side database engine, SQL Server. For example, a company might equip each member of its sales force with a Windows CE device. When a salesperson is visiting customers, a SQL

1. Some material in this chapter first appeared in an article we wrote, “SQL Server CE: New Version Lets You Store and Update Data on Handheld Devices,” MSDN Magazine 16(6): June 2001; available at http://msdn.microsoft.com/msdnmag in the Back Issue Archive. Reprinted with permission of MSDN Magazine.