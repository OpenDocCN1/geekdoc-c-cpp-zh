
To create services using an application configuration file, you need to add a section handler for the workflow runtime and then add services to this section as shown here:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section Name="WF"
      Type="System.Workflow.Runtime.Configuration.WorkflowRuntimeSection,
      System.Workflow.Runtime, Version=3.0.0.0, Culture=neutral,
      PublicKeyToken=31bf3856ad364e35" />
  </configSections>
  <WF Name="Hosting">
    <CommonParameters>
     <Services>
       <add type="System.Workflow.Runtime.Hosting.SqlWorkflowPersistenceService,
       System.Workflow.Runtime, Version=3.0.0.0, Culture=neutral,
       PublicKeyToken=31bf3856ad364e35"
       connectionString="Initial Catalog=WFData Data Source=.;
       UnloadOnIdle=true
       LoadIntervalSeconds="2"/>
       <add type="System.Workflow.Runtime.Tracking.SqlTrackingService,
       System.Workflow.Runtime, Version=3.0.0.0, Culture=neutral,
       PublicKeyToken=31bf3856ad364e35"
       connectionString="Initial Catalog=WFData Data Source=.;
       UseDefaultProfile=true"/>
     </Services>
   </CommonParameters>
  </WF>
</configuration>
```

Within the configuration file, you have added the WF section handler (the name is unimportant but must match the name given to the later configuration section) and then created the appropriate entries for this section. The <Services> element can contain an arbitrary list that consists of a .NET type and then parameters that will be passed to that service when constructed by the runtime.

To read the configuration settings from the application configuration file, you call another constructor on the runtime, as shown here:

```
using(WorkflowRuntime workflowRuntime = new WorkflowRuntime("WF"))
{
    .
    .
    .
}
```

This constructor will instantiate each service defined within the configuration file and add these to the services collection on the runtime.

The following sections describe some of the standard services available with WF.

## The Persistence Service

When a workflow executes, it may reach a wait state. This can occur when a delay activity executes or when you are waiting for external input within a ListenActivity. At this point, the workflow is said to be idle and as such is a candidate for persistence.

Let's assume that you begin execution of 1,000 workflows on your server, and each of these instances becomes idle. At this point, it is unnecessary to maintain data for each of these instances in memory, so it would be ideal if you could unload a workflow and free up the resources in use. The persistence service is designed to accomplish this.

When a workflow becomes idle, the workflow runtime checks for the existence of a service that derives from the WorkflowPersistenceService class. If this service exists, it is passed the workflow instance, and the service can then capture the current state of the workflow and store it in a persistent storage medium. You could store the workflow state on disk in a file, or store this data within a database such as SQL Server.

The workflow libraries contain an implementation of the persistence service, which stores data within a SQL Server database — this is the SqlWorkflowPersistenceService. In order to use this service, you need to run two scripts against your SQL Server instance. One of these constructs the schema, and the other creates the stored procedures used by the persistence service. These scripts are, by default, located in the C:\Windows\Microsoft.NET\Framework\v3.5\Windows Workflow Foundation\SQL\EN directory.

The scripts to execute against the database are SqlPersistenceProviderSchema.sql and SqlPersistenceProviderLogic.sql. These need to be executed in order, with the schema file first and then the logic file. The schema for the SQL persistence service contains two tables: InstanceState and CompletedScope. These are essentially opaque tables, and they are not intended for use outside the SQL persistence service.

When a workflow idles, its state is serialized using binary serialization, and this data is then inserted into the InstanceState table. When a workflow is reactivated, the state is read from this row and used to reconstruct the workflow instance. The row is keyed on the workflow instance ID and is deleted from the database once the workflow has completed.

The SQL persistence service can be used by multiple runtimes at the same time — it implements a locking mechanism so that a workflow is accessible by only one instance of the workflow runtime at a time. When you have multiple servers all running workflows using the same persistence store, this locking behavior becomes invaluable.

To see what is added to the persistence store, construct a new workflow project and add an instance of the SqlWorkflowPersistenceService to the runtime. The following code shows an example using declarative code:

```
using(WorkflowRuntime workflowRuntime = new WorkflowRuntime())
{
    workflowRuntime.AddService(
        new SqlWorkflowPersistenceService(com, true, new TimeSpan(1,0,0),
        new TimeSpan(0,10,0));
    // Execute a workflow here.
}
```

If you then construct a workflow that contains a DelayActivity and set the delay to something like 10 seconds, you can then view the data stored within the InstanceState table. The 05 WorkflowPersistence example contains the preceding code and executes a delay within a 20-second period.

The parameters passed to the constructor of the persistence service are shown in the following table.

| PARAMETER | DESCRIPTION | DEFAULT |
|---|---|---|
| ConnectionString | The database connection string used by the persistence service. | None |
| UnloadOnIdle | Determines whether a workflow is unloaded when it idles. This should always be set to true; otherwise no persistence will occur. | False |
| InstanceOwnershipDuration | This defines the length of time that the workflow instance will be owned by the runtime that has loaded that workflow. | None |
| LoadingInterval | The interval used when polling the database for updated persistence records. | 2 Minutes |

These values can also be defined within the configuration file.

## The Tracking Service

When a workflow executes, it might be necessary to record which activities have run, and in the case of composite activities such as the IfElseActivity or the ListenActivity, which branch was executed. This data could be used as a form of audit trail for a workflow instance, which could then be viewed at a later date to prove which activities executed and what data was used within the workflow. The tracking service can be used for this type of recording and can be configured to log as little or as much information about a running workflow instance as is necessary.

As is common with WF, the tracking service is implemented as an abstract class called TrackingService, so it is easy to replace the standard tracking implementation with one of your own. There is one concrete implementation of the tracking service available within the workflow assemblies — this is the SqlTrackingService.

To record data about the state of a workflow, it is necessary to define a TrackingProfile. This defines which events should be recorded, so you could, for example, record just the start and end of a workflow and omit all other data about the running instance. More typically, you will record all events for the workflow and each activity in that workflow to provide a complete picture of the execution profile of the workflow.

When a workflow is scheduled by the runtime engine, the engine checks for the existence of a workflow tracking service. If one is found, it asks the service for a tracking profile for the workflow being executed, and then uses this to record workflow and activity data. You can, in addition, define user tracking data and store this within the tracking data store without needing to change the schema.

The tracking profile class is shown in Figure 57-19. The class includes collection properties for activity, user, and workflow track points. A track point is an object (such as WorkflowTrackPoint) that typically defines a match location and some extra data to record when this track point is hit. The match definition defines where this track point is valid — so for example, you could define a workflowTrackPoint, which will record some data when the workflow is created, and another to record some data when the workflow is completed.

![](img/70ec1e507fa16a933b9a183760a019c9_1842_0.png)

FIGURE 57-19

Once this data has been recorded, it may be necessary to display the execution path of a workflow, as in Figure 57-20. This shows the workflow that was executed, and each activity that ran includes a glyph to show that it executed. This data is read from the tracking store for that workflow instance.

To read the data stored by the SqlTrackingService, you could execute queries against the SQL database directly; however, Microsoft has provided the SqlTrackingQuery class defined within the System.Workflow.Runtime.Tracking namespace for this purpose. The following example code shows how to retrieve a list of all workflows tracked between two dates:

```
public IList<SqlTrackingWorkflowInstance> GetWorkflows
    (DateTime startDate, DateTime endDate, string connectionString)
{
    SqlTrackingQuery query = new SqlTrackingQuery(connectionString);
    SqlTrackingQueryOptions queryOptions = new SqlTrackingQueryOptions();
    query.StatusMatchUntilFile = startDate;
    query.StatusMatchUntilFile = endDate;
    return (query.GetWorkflows(queryOptions));
}
```

This uses the SqlTrackingQueryOptions class, which defines the query parameters. You can define other properties of this class to further constrain the workflows retrieved.

In Figure 57-20 you can see that all activities have executed. This might not be the case if the workflow were still running or if there were some decisions made within the workflow so that different paths were taken during execution. The tracking data contains details such as which activities have executed, and this data
