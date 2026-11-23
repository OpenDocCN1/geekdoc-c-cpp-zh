
Currently, you can create five types of service:

- ASP.NET Web role — This is a standard Web service that will host an ASP.NET application in the cloud. You would include one of these to provide a visible user interface to your cloud.
- MVC 2 Web role — This is a Web service that will host an application built using the ASP.NET MVC Framework.
- WCF Web role — This is a Web service that includes one or more WCF services. You would include one of these to provide Web Services in your application.
- Worker role — This is a nonvisible application that will run within your cloud. Typically, these are background tasks needed by your Web application, or calculation services. For example, you might have a worker role to transfer orders to a fulfillment service, or a worker role that processes data to determine trends.
- CGI Web role — This is a Web service that is designed to run Web applications written in PHP, Python, Ruby, or other non-ASP.NET languages.

For now, add a single Web role to the application, called `TodoWeb`. After adding the Web role, set the name by clicking the pencil icon. This will be the user interface to the application.

The Web role looks and works exactly like an ASP.NET application: You get an initial `default.aspx` page, and it includes a `web.config` file and the jQuery script libraries. The one difference is the addition of a `WebRole.vb` file. This file contains two methods:

- **OnStart** — This method overrides the method in the base class `RoleEntryPoint`. This is called when the role is initialized within the Azure fabric, and could be thought of as analogous to a constructor. You can perform any initialization required at this point. The method should return true if the role is ready to participate in the Azure environment, or false if something prevents it from doing so. For example, you could connect to your data sources here. If they were not available for some reason, you could set `OnStart` to false to prevent the Web role from initializing.
- **RoleEnvironmentChanging** — This is an event the Azure environment may call when some change has been made to the configuration of a running instance. This enables your application to reload the configuration settings and act accordingly.

After a brief grind or two of your hard drive, you should see something like Figure E-13 in the Solution Explorer. In addition to the ASP.NET application, you have the Windows Azure project that consists of the single Web role you added, and two configuration files.

The two configuration files identify the port that the Web role will listen on, as well as the size and number of instances that will run. You can edit these files by hand, but it is much easier to use Visual Studio to edit them. Right-click on `TodoWeb` in the Roles folder and select Properties to configure your Web application. From the Configuration tab (see Figure E-14) you can set the following:

- **The trust level of the application** — Full trust enables all access (with the obvious exceptions regarding directly accessing the computer). Windows Azure partial trust works basically like Medium Trust in ASP.NET (see Chapter 34). However, it is even more restrictive, particularly around accessing environment variables or file IO.
- **The number of instances your application will run** — This can be changed later from the Azure management screens.
- **The "size" of the virtual machine that will run your application** — These are basic combinations of number of CPUs, memory size, and disk space. While they will change as the underlying computers become more powerful, as of this writing the available sizes map to the following capacities:

| VM SIZE | CPU CORES | MEMORY | DISK SPACE |
|---|---|---|---|
| Small | 1 | 1.7 GB | 250 GB |
| Medium | 2 | 3.5 GB | 500 GB |
| Large | 4 | 7 GB | 1 TB |
| ExtraLarge | 8 | 15 GB | 2 TB |

![](img/855329d412afe94041d9d66af91073f1_1258_0.png)

Whether the Web role works using HTTP, HTTPS, or a combination of the two — If your application receives any secure information from the user, you should use HTTPS. Otherwise, HTTP should be good enough for most uses.

In addition, you configure the endpoints using the Endpoints tab of the configuration (see Figure E-15). This tab enables you to define the ports used by the Web role, as well as the certificate to use for HTTPS.

![](img/855329d412afe94041d9d66af91073f1_1259_0.png)

![](img/855329d412afe94041d9d66af91073f1_1259_1.png)

FIGURE E-14

FIGURE E-15

You use the Settings tab to define any additional settings for your project, just as you do for other projects. However, while you’re working in the development environment, it’s a good idea to set the application to use the connection strings appropriate to the development environment rather than attempt to access the services deployed to the cloud. Click the Add Setting button, and name the new setting DataConnectionString, and the type ConnectionString. Click the ellipses on the value property to display the Storage Connection String dialog (see Figure E-16).

![](img/855329d412afe94041d9d66af91073f1_1259_2.png)

For now, select the first option, “Use development storage.” As you can probably guess, when it comes time to deploy this application to the cloud, you will need to enter your credentials in order to access the services. Once you have saved the setting, the Settings tab should appear like Figure E-17.

![](img/855329d412afe94041d9d66af91073f1_1259_3.png)

FIGURE E-17

You work with the Web role just as you would any other ASP.NET site. In this case, the application will be a simple to-do list.

## Using Table Storage

The application must save the to-do items, along with whether they are completed. Normally, this would be in a SQL Server database, but here we’ll use the Azure table storage to save that information.

To use table storage, you need to define a class that represents the data to be saved. This class needs to provide properties for the attributes of your data, along with `TimeStamp`, `PartitionKey`, and `RowKey` properties. The `PartitionKey` and `RowKey` properties are used to uniquely identify each item in the storage, and the `TimeStamp` property identifies when the item was last changed. In addition, you need to add a `<DataServiceKey("PartitionKey", "RowKey")>` attribute to your class. This is used to identify the key fields to the Data Services infrastructure.

To avoid all that effort, you can instead simply inherit your class from the provided `TableServiceEntity` class. This provides all the changes listed above. The `Task` class used by the project is kept intentionally simple:

```
Imports Microsoft.WindowsAzure.StorageClient

Public Class Task
    Inherits TableServiceEntity

    Public Property Name As String
    Public Property IsComplete As Boolean

    Public Sub New()
        ' needed to set the PartitionKey and RowKey
        ' for each instance
        ' normally, you would want to have multiple partitions
        ' to spread the data out across servers
        PartitionKey = DateTime.Now.ToString("^")
        ' RowKey must be unique on each partition
        data = String.Format("{0:10}", DateTime.Now.Ticks)
        RowKey = String.Format("^{0:1}",
            Guid.NewGuid.ToString)
    End Sub
End Class
```

Code snippet from CloudToDo

As you can see, the `Task` class will track the name of the task, and a Boolean flag marks whether the task has been completed. The `PartitionKey` and `RowKey` properties are assigned in the constructor for the class. Here, all the tasks are assigned a partition based on the date they are created. You should select a `PartitionKey` so that your entries are distributed across multiple storage nodes. For example, you might assign the `PartitionKey` based on the date of entry (as done here), the first letters of the filename, or an album organizing a collection of photos.

The `RowKey` acts like the unique index for each partition, so you should select a value that is guaranteed to be unique. In addition, items are sorted within each partition based on the `RowKey`. In the preceding example, the `RowKey` is assigned based on the system time when the object is created (in ticks), with a GUID added at the end to ensure uniqueness, even if multiple entries are added simultaneously.
