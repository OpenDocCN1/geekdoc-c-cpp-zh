with the to-be-written Proxy class to synchronize data between device and server. In production, if the service is moved to a different server, the SyncProvider and SyncAgent classes will remain unchanged; the Proxy class, or at least its URL property, will need to be updated.

At this point, the Configure Data Synchronization Wizard has written as much skeleton code as it can. We need to finish developing the service and then complete the client.

# 8.6.2.2 Completing the Service

Our application is being developed, in part, as a learning tool. To help us present the completion of each individual project as clearly as possible, we are going to separate each project into its own Visual Studio 2008 solution. There is no technical need for doing this, but it does make it easier to focus on the Data Synchronization Services project first and then the Smart Device client project second.

We begin our work on the service by removing two files that came with the WCF Service project template, as they are not needed for a Data Synchronization Service. We mentioned at the time we added the project that we would be removing them. So, we now delete the IService1.cs and Service1.cs files from the project.

What we now are interested in is the code in the CustCache.SyncContract.cs file. In writing this file, the Configure Data Synchronization Wizard did three things: It made one wrong assumption about our consuming client application, it tried to help us transition the service from a WCF Service to a Data Synchronization Service, and it had to specify a default URL. To complete our service application, we need to address all three.

First, the wrong assumption: The wizard did not know that all our client would be a Smart Device client, and that a Smart Device client must use XML serialization when passing objects to/from the service. We need to specify XML serialization, and we do that by adding an [XmlSerializerFormat()] code attribute to the ICustCacheSyncContract definition that is located at the end of the CustCache.SyncContract.cs code file, as shown in Listing 8.10.

# LISTING 8.10: The Attributed ICustCacheSyncContract Class

```
[ServiceContractAttribute()]
[XmlSerializerFormat()]
public interface ICustCacheSyncContract
{
```