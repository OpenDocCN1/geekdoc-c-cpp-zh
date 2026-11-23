
## Cost Savings

While computers have become relatively inexpensive commodity items for most companies, they still have a cost. The first major decision you face when buying a new computer is whether to buy it for your current needs and capacity or target some future anticipated capacity. In addition to the capital outlay required to buy the computer, it also has costs associated with maintenance. Someone needs to set up software on the machine, install patches as necessary, and, most importantly, back up the computer and restore data as needed. In a traditional computing environment, this can be a single person’s full-time job. In addition, by entering this market in a serious way, the initial cost of the computer is the only cost involved. In addition to these ongoing expenses, you also will likely need to upgrade the computer(s), adding more expense.

The argument here for cloud computing is that someone else is managing the actual computer(s), and you simply provide the software. If you need more capacity, you turn on new servers as needed. These changes are transparent to users, and can be done rapidly in the case of highly variable needs. Compare that to getting a new physical computer ready and able to receive requests. Even if you overnight the computer from your supplier, you still need to configure it, load software, and add it to your network or data center. With cloud computing, you have a system that is backed up regularly, fully patched, and will likely be upgraded regularly.

## Parallel Processing

While most applications that have a user interface spend a lot of time just waiting for input, some applications do a large amount of processing — for example, an application that accesses a data warehouse to determine customer shopping trends, or an application that processes video. These applications typically don’t have sexy UIs, and just spend their time crunching away at numbers.

The traditional solution in this scenario is to have multiple computers process the data. Speeding up the calculations is a matter of adding a new server to the set. However, as mentioned earlier, this is not just a simple matter of buying a new server. A number of ongoing costs are involved.

Here, the argument for cloud computing is quite strong. By leveraging the cloud, you gain the benefits of flexible control over the available computing power, and the costs become more predictable.

## The Case against Cloud Computing

While the above cases show scenarios where cloud computing can be useful, there are also arguments against putting your applications and data into the cloud:

- Your data is no longer under your control. With all of your data in the cloud, you are now relying on the cloud provider to maintain, backup, and (at least partly) secure your data. In addition, you must trust them to not access or share your data.

- While one of the key benefits of cloud computing is providing multiple points of failure, your application can still be taken down by failure of the cloud computing vendor. There have been a few very visible (and lengthy) outages by Amazon, Google and others. Some of these outages have been caused by relatively trivial factors, such as a technician altering the network routing.

- Some developers feel that the development model and constraints that the cloud environment imposes is too big a change. For example, while working with SQL Azure is mostly like working with SQL Server, there are some missing features. If your application depends on these features, then obviously cloud computing is not for you.

- While the cost of cloud computing is variable, it may not actually save you money in the long run. As with many decisions regarding long term costs, you would need to determine this for yourself based on your required server capacities, the available hardware, and replacement schedules.

## AZURE

Windows Azure is Microsoft's cloud platform. It consists of a number of servers located within Microsoft data centers (see Figure E-3). The Azure platform consists of three main components:

- The Fabric (also known as the AppFabric, short for application fabric), which integrates the servers and creates the base cloud services

- The Storage services, which store the data to be used by the various parts of the cloud

- The Compute service, which represents the developer-centric part of the cloud, hosting the Web and worker roles of their applications

The following sections look at these three components in more detail.

![](img/855329d412afe94041d9d66af91073f1_1251_0.png)

### The Fabric

The servers that represent Azure run software that creates a consistent environment, called the Azure Fabric (or AppFabric if you don't like typing). This fabric is what a normal data center into a cloud center, and it consists of fabric agents running on each of the servers in the data center, as well as multiple controllers that manage the agents (see Figure E-4). The fabric controllers manage the virtual machines running on the servers, so if one of the servers crashes or needs to be taken offline for maintenance, the fabric controller can start a new virtual machine to carry on. In addition, the fabric controller provides load balancing between the various Web roles that might be running a website.

The fabric also includes a number of servers providing data storage. When a request is made to save data, it is actually written to multiple locations simultaneously. This ensures that the failure of a single component does not affect the operation of the whole.

![](img/855329d412afe94041d9d66af91073f1_1252_0.png)

As you likely don't have your own AppFabric for testing purposes, you might worry about developing Azure applications. However, a development environment is installed with the Azure Tools for Visual Studio. This enables you to create and test your applications within a simulated Azure environment that behaves like the live AppFabric. You can access this development by clicking the icon in the notification area of the task bar (see Figure E-5).

![](img/855329d412afe94041d9d66af91073f1_1252_1.png)

From the icon, you can stop the development Fabric and storage services. In addition, you can view the root URLs used by the three Storage services (see Figure E-6), as well as the current applications loaded in the Fabric (see Figure E-7).

![](img/855329d412afe94041d9d66af91073f1_1252_2.png)

![](img/855329d412afe94041d9d66af91073f1_1252_3.png)

The Development Fabric window enables you to view the trace logs of the various running Web and worker roles, as well as view the current settings for these running services.

### Storage Services

The Storage services provide the means of saving data for your cloud applications. Why not just let you use existing data storage mechanisms? The main problem with allowing you to just write as needed is that your code is running inside multiple virtual machines. If you were allowed to use file I/O and write to the hard drive, Azure would have to ensure that this data was written consistently across all of the virtual machines running your application. In addition, it would have to duplicate this data in any new virtual machines that might start after the data was written. As you can imagine, these would be very difficult problems to solve.

Instead, Windows Azure provides four storage mechanisms for saving data:

- Blob storage
- Table storage
- Queues
- SQL Azure

These are actually provided by separate instances within the cloud, and not dependant on your applications. All of your data is stored multiple times throughout the cloud — for redundancy and reliability — as well as backed up and maintained.

### Blob Storage

The simplest form of storage available within Azure is blob storage. As the name implies, blob (Binary Large Object’s) storage simply gives you a set of space to store binary information. Blobs are created within containers, and can be quite large (they have a maximum individual size of 50GB). Each container may hold multiple blobs, but there is no real hierarchy such as you have on your disk drive.

Blobs are excellent storage when you have video or audio data, or when you want to create your own storage mechanism (maybe you want to keep a 50GB XML file in the cloud for some reason). You access these blobs using a REST interface, and with a URL like one of the following:

```
http://(your account).blob.core.windows.net/(container)/(blob)
http://127.0.0.1:10000/devstoreaccount1/(container)/(blob)
```

The first URL scheme is used when accessing the live servers, while the second is used when accessing storage in the development environment.

WCF Data Services (see Chapter 12) makes working with these URLs (and blob storage) fairly transparent to the developer.

### Table Storage

The next form of storage available with Azure is table storage. While the name implies database access, it is actually much simpler than that. Table storage enables you to create one or more tables for your application. Each table consists of one or more entities; and each entity has one or more properties, each with a name, a value, and a type. All of that sounds like a normal database, but the difference is in the details. The primary differences between a storage table and a database table are as follows:

- A storage table is not stored within a relational database.
- You cannot use SQL to query a storage table, nor do you use ADO.NET to access it. Instead, you use WCF Data Services to access them.
- Each entity within a table might have different sets of properties. That is, the individual “rows” of data within a table do not have to match a specific schema.
- When you edit an entity, the entire entity is considered altered. That is, changing a single property of the entity means that the entire entity is considered changed.
