
- Views
- Stored procedures
- Functions
- Synonyms
- Types
- Assemblies

In general, you can create new database objects, edit or delete existing ones, and, where appropriate, query data from a database object (such as a table or view).

> **Note**
> 
> The level of functionality and the number of object types you can access through the Server Explorer depends on both the version of Visual Studio you are using and the version of the database you are connecting to. In other words, not all functions are supported across all databases. The Visual Database Tools interact most effectively with Microsoft SQL Server, although most basic functions are supported against a variety of other relational databases.

> **Note**
> 
> In prior versions of Visual Studio, you could also access database diagrams from within Server Explorer. This is no longer true. If you are working with a SQL Server database, you will need to use the SQL Server Management Studio tools that ship with the database to edit diagrams outside of Visual Studio.

## Server Components

The Servers node in Server Explorer exposes various remote or local services and resources for direct management or use within a Visual Studio project. In essence, it is a management console for server-based components. By default, your local machine is visible here as a server; to add other servers, right-click the Servers node and select Add Server or click the Connect to Server button in the Server Explorer toolbar. A dialog box prompts you for a computer name or IP address for the server; this dialog box also supports the capability to connect via a different set of credentials.

Under the Servers node, the following component categories appear as child nodes:

- Event Logs
- Management Classes
- Management Events
- Message Queues
- Performance Counters
- Services

Other component categories might also choose to register for display under the Servers node; the preceding list, however, represents the default, out-of-the-box functionality provided by Visual Studio 2015.

### Event Logs

Under the Event Logs node, you can administer the separate application, security, and system event logs for the connected server. This includes clearing event log entries or drilling into and inspecting individual event log entries. Highlighting an event log or event log entry causes its properties to display in the Visual Studio property window, enabling you to view and edit their values. If you drag and drop one of the event logs into a project, a System.Diagnostics.EventLog or System.Diagnostics.EventLogEntry component instance is automatically created.

### Management Classes

The items under the Management Classes node represent various Windows Management Instrumentation (WMI) classes. Each of these classes maps to a logical or physical entity associated with a server. The available classes are shown in Table 5.8.

| Title | WMI Class |
| :--- | :--- |
| Desktop Settings | Win32_Desktop |
| Disk Volumes | Win32_LogicalDisk |
| My Computer | Win32_ComputerSystem |
| Network Adapters | Win32_NetworkAdapter |
| Network Connections | Win32_NetworkConnection |
| NT Event Log Files | Win32_NTEventLogFile |
| Operating Systems | Win32_OperatingSystem |
| Printers | Win32_Printer |
| Processes | Win32_Process |
| Processors | Win32_Processor |
| Services | Win32_Service |
| Shares | Win32_Share |
| Software Products | Win32_Product |
| System Accounts | Win32_SystemAccount |
| Threads | Win32_Thread |

TABLE 5.8 WMI Management Class Nodes

A thorough discussion of WMI is beyond the scope of this chapter and this book; in summary, however, each of these nodes exposes various WMI class property groups (such as precedents, antecedents, settings, dependents, and so on), and, in turn, each of these property groups exposes a span of commands, enabling you to directly affect a resource on the server.

One simple example of how you might use this capability is to set access information for a share exposed on a remote server. When you expand nodes in the Server Explorer down to the share (via the Disk Volumes node), access to the share information is gained via the shortcut menu on the share. In this example, you would select the SetShareInfo action, which initiates a WMI dialog box allowing you to change various share attributes such as the description and maximum allowed users.

### Management Events

The Management Events node contains a list of event queries; essentially, these are “listeners” that you establish to periodically poll the WMI event system on the server. These event queries are established through a dialog box. (See Figure 5.11; you launch the dialog box by selecting Add Event Query on the shortcut menu.) When an event is created, a child node to the Management Events node is created, and under this node, actual event instances appear.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_236_0.png)

FIGURE 5.11 Creating a Management Event query.

### Message Queues

If message queuing is installed on the target server, the Message Queues node displays all the available message queues, along with any messages currently residing in each queue.

### Performance Counters

You can view every performance counter installed on the target computer in the Performance Counters node. Each performance counter is displayed within its category. Performance counter instances, if available, are also displayed.

### Services

Each installed service is enumerated under the Services node.

## Programming with Server Explorer

Beyond enabling you to examine and manipulate data connections and server resources, the Server Explorer serves another task: by dragging and dropping items from the Server Explorer onto a Visual Studio design surface, you can quickly create components in code that directly reference the item in question. For example, dragging the Application Log node (from Servers, Event Logs) onto an existing Windows form creates a System.Diagnostics.EventLog component instance that is preconfigured to point to the application log. You can then immediately write code to interact with the event log component. You can use the same process to quickly embed message queue access into your application or read from/write to a performance counter. Table 5.9 lists the various possible drag-and-drop operations, along with their results.

| Under This Node | Dragging This | Does This |
| :--- | :--- | :--- |
| Event Logs | Event Log Category (for example, Application or System) | Creates a System.Diagnostics.EventLog component instance, configured for the appropriate event log |
| Management Classes | Management Class instance | Creates the appropriate WMI/CIMv2 component instance |
| Management Events | Management Event Query | Creates a System.Management.ManagementEventWatcher component instance |
| Message Queues | Message Queue instance | Creates a System.Messaging.MessageQueue component instance for the selected queue |
| Performance Counters | Performance Counter or counter instance | Creates a System.Diagnostics.PerformanceCounter component instance, configured for the appropriate counter |
| Services | Service | Creates a System.ServiceProcess.ServiceController, provisioned for the indicated service |

TABLE 5.9 Server Explorer Drag and Drop

### Note

Data connection items in the Server Explorer cannot be dragged onto a design surface. For more information regarding drag-and-drop development of database solutions, see Chapter 13.

## Azure

The Azure node in Server Explorer is a central place for managing all the resources associated with your Azure subscription accounts. If you have a valid Azure account, connecting to it from Server Explorer will give you quick access to edit and configure your cloud-based databases, websites, and other services.

For example, editing the HTML for an Azure hosted web page is as simple as connecting to your subscription, expanding the websites node, and then double-clicking on the web page to load it into Visual Studio. Figure 5.12 shows a simple “about” page being edited within Visual Studio.
