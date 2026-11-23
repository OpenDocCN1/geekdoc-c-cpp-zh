
arrive within a specified time. This workflow then has a number of periods of execution, and other times when it is dormant and could be unloaded from memory. Before being unloaded, however, it is necessary to define a point in the workflow where processing can be resumed, and this is where bookmarks are used.

To define a bookmark, you need a custom activity that derives from NativeActivity. You can then create a bookmark within the Execute method, and when the bookmark has been resumed your code will continue. The example activity below defines a simplistic Task activity that creates a bookmark, and on resumption at the point of that bookmark, the activity completes.

```
public class Task : NativeActivity<Boolean>
{
    [RequiredArgument]
    public InArgument<string> TaskName { get; set; }

    protected override bool CanInduceIdle
    {
        get { return true; }
    }

    protected override void Execute(NativeActivityContext context)
    {
        context.CreateBookmark(TaskName.Get(context),
            new BookmarkCallback(OnTaskComplete));
    }

    private void OnTaskComplete(NativeActivityContext context,
        Bookmark bookmark, object state)
    {
        bool taskOK = Convert.ToBoolean(state);
        this.Result.Set(context, taskOK);
    }
}
```

The call to CreateBookmark passes the name of the bookmark and also a callback function. This callback will be executed when the bookmark is resumed. The callback itself is passed an arbitrary object, which in this case is a Boolean, as we’ve decided that each task should report success or failure, and we can then use this to decide on the next steps in the workflow. There’s nothing to stop you from passing any object into the workflow — it could be a complex type with many fields.

So that’s the activity written — now we need to alter the hosting code so as to resume at the point of the bookmarks. But there is another problem — how does the hosting code know that a workflow has created a bookmark? If it’s the host’s responsibility to resume from the bookmark, it needs to know that one exists.

The Task we’ve created above really needs to do some more work — telling the outside world that a task has been created. In a production system, this would typically result in an entry being stored in a queue table, and this queue would be presented to the call center staff as a job list.

Communicating with the host is subject of the next section, “Extensions.”

## Extensions

An extension is simply a class or interface that is added to the runtime context of a workflow application. In Workflow 3.x these were called Services, however that clashed with WCF Services, so these have been renamed _extensions_ in Workflow 4.

You will typically define an interface for your extensions and then provide a runtime implementation of this interface. Your activities will simply call the interface, and this allows the implementation to change as necessary. A good example of an extension is something that sends an e-mail. You could create a `SendEmail` activity that would call the extension within its Execute method, and then you could define an SMTP based e-mail extension or an Exchange-based outlook extension to actually send the e-mail at runtime. Your activity wouldn’t need to be changed to use any e-mail provider — you can just plug in a new one by altering the application configuration file.

For the task sample, we need an extension that will be notified when the Task activity is about to wait at its bookmark. This could write the name of the bookmark and other pertinent information into a database so that a task queue could then be presented to the user. We’ll use the following interface to define this extension:

```
public interface ITaskExtension
{
    void ExecuteTask(string taskName);
}
```

The task activity can then be updated to notify the task extension that it’s executing by modifying the ExecuteActivity method as follows:

```
protected override void NotifyActivityContext(NativeActivityContext context)
{
    context.CreateBookmark(TaskName.Get(context),
        new BookmarkCallback(OnTaskComplete));
    context.GetExtension<ITaskExtension>()
        .ExecuteTask(TaskName.Get(context));
}
```

The context object passed to the Execute method is queried for the ITaskExtension interface and then the code calls the ExecuteTask method. The workflow application maintains a collection of extensions, so you can create a class that implements this extension interface, which can then be used to maintain the list of tasks. You could then construct and execute a new workflow, and each task would then notify the extension when it was executed. Some other process might look at the task list and present this to the end user.

To keep things simple in the sample code, we’ve created just one workflow instance. This instance contains a Task activity followed by an If, which outputs a message according to whether the user accepts or rejects the task.

## Putting It All Together

Now you can run, persist, and unload a workflow, and also deliver events into that workflow via bookmarks; the last part is reloading the workflow. When using WorkflowApplication, you can call Load and pass through the unique ID of the workflow. Every workflow has a unique ID that can be retrieved from the WorkflowApplication object by calling the Id property. So, in pseudo-code, our workflow-hosting application is as follows:

```
WorkflowApplication app = BuildApplication();
Guid id = app.Id;
// ...
// Wait for a while until a task is created, then reload the workflow
app = BuildApplication();
app.Load(id);
app.ResumeBookmark();
```

The sample code provided is a little more complex than the preceding, as it also includes an implementation of the ITaskExtension interface, but the code follows the earlier pattern. You may notice two calls to the BuildApplication method. This is one we’ve used in the code to construct a WorkflowApplication instance and to set up all required properties, such as the InstanceStore and the delegates for Completed and PersistableIdle. After the first call, we execute the Run method. This begins execution of a new instance of the workflow.

The second time the application is loaded is after a persistence point, so by that point the workflow has been unloaded, hence, the application instance is also essentially dead. We then construct a new WorkflowApplication instance, but instead of calling Run, we call the Load method, which uses the persistence provider to load up an existing instance from the database. This instance is then resumed by calling the ResumeBookmark function.

If you run the example, you'll see a prompt onscreen. While that prompt is there the workflow is persisted and unloaded, and you can check this by running SQL Server Management Studio and executing the command shown in Figure 44-13.

![](img/70ec1e507fa16a933b9a183760a019c9_1388_0.png)

FIGURE 44-13

Workflow instances are stored within the InstancesTable of the System.Activities.DurableInstancing schema. The entry shown in Figure 44-13 is the persisted instance of the workflow running on my machine.

When we continue the workflow it will eventually complete, and at that point the workflow will be deleted from the instances table, as there's an option on the instance store exposed as the InstanceCompletionAction, which by default is set to DeleteAll. This ensures that any data stored in the database for a given workflow instance will be deleted once that workflow completes. This is a sensible default, as once a workflow completes you would normally not expect any data to hang around. You can change this option when you define the instance store by setting the instance completion action to DeleteNothing.

If you now continue running the test application and then retry the SQL command from Figure 44-13, you should notice that the workflow instance has been deleted.

## WorkflowServiceHost

A long way back in this chapter we mentioned that there were three ways to host workflows — the last one is by using the WorkflowServiceHost class which exposes a workflow through WCF. One of the major areas that Workflow is destined to be used for is as the back-end to WCF services. If you think about what a typical WCF service does, it's usually a bunch of related methods that are typically called in some sort of order. The main problem here is that you could call these methods in any order, and usually you need to define the ordering so that, for example, the order details are not uploaded before the order itself.

With Workflow you can easily expose WCF services that also have a notion of method ordering. The main classes you'll use here are the Receive and the Send activities. In the code for this example (which is available in the 07_WorkflowAsServices solution), the scenario used is an estate agent (a Realtor if you're in the United States) who wishes to upload information about a property to a web site.

The first call to the service will construct a new workflow instance, and this call will return a unique ID that is used in subsequent calls to the service. We'll then use this unique ID in subsequent calls, as this will identify which workflow instance on the server we wish to communicate with. Workflow uses a facility called “correlation” to map an incoming request to a workflow instance. Here, we're using message-based correlation to link a property of the incoming message with an existing workflow instance. The workflow we'll use for this example is outlined in Figure 44-14.
