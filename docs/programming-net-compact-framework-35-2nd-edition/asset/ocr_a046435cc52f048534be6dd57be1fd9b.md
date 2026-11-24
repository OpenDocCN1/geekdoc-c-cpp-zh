shifting much of the development workload from the database administrator to the application developer.

A discussion of Data Synchronization Services could easily fill an entire chapter, perhaps even an entire book. What we will do here is provide some basic background information and then walk through the development of a simple Data Synchronization Service; one that is specific to .NET Compact Framework clients.

# 8.6.1 Understanding Data Synchronization Service Requirements

A Data Synchronization Service is a Web service. Like any Web service, it is accessible via a URL and contains a class of functionality whose methods can be invoked via a Web protocol. The standard for Data Synchronization Services, that is, the interface definition specified by the .NET Framework, mandates only four methods.

+   1. ApplyChanges: Receive all changes that have occurred on the client since the last exchange of data (i.e., since the last synchronization) and apply them on the server.
+   2. GetChanges: Retrieve all changes that have been made by other uses on the server since the last synchronization and deliver them to the client.
+   3. GetSchema: Retrieve schema information regarding the tables that participate in the synchronization from the server and deliver it to the client.
+   4. GetServerInfo: Retrieve the name and description of the tables that participate in the synchronization from the server and deliver them to the client.

Normally, the service combines the first two methods in the preceding list into a single method call named Synchronize.

Although few in number, these methods represent an extensive amount of functionality, for implied in ApplyChanges and GetChanges is concurrency conflict detection. That is, the service must work in conjunction with the client application and the server-side data store to detect whether the client is attempting change data that was modified on the server by some other user as it was being modified on the client. Furthermore, the service should give the client a choice between the following.