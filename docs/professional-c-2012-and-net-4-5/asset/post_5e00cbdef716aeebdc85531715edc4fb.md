
```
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

The call to CreateBookmark passes the name of the bookmark and also a callback function. This callback executes when the bookmark resumes. The callback is passed an arbitrary object, which in this case is a Boolean because you decided that each task should report success or failure, and you can then use this to decide on the next steps in the workflow. There's nothing to stop you from passing any object into the workflow—it could be a complex type with many fields.

So that's the activity written; you now need to alter the hosting code to resume at the point of the bookmarks. But there's another problem. How does the hosting code know that a workflow has created a bookmark? If it's the host's responsibility to resume from the bookmark, it needs to know that one exists.

The Task you created needs to do some more work—telling the outside world that a task has been created. In a production system, this would typically result in an entry being stored in a queue table, and this queue would be presented to the call center staff as a job list.

Communicating with the host is the subject of the next section.

## Extensions

An extension is simply a class or interface added to the runtime context of a workflow application. In WF 3.x these were called Services; however, that clashed with WCF Services, so these have been renamed extensions in WF 4.

You typically define an interface for your extensions and then provide a runtime implementation of this interface. Your activities simply call the interface, and this allows the implementation to change as necessary. A good example of an extension is something that sends an e-mail. You could create a SendMail activity that calls the extension within its Execute method, and then you can define an SMTP-based e-mail extension or an Exchange-based outlook extension to actually send the e-mail at runtime. Your application wouldn't need to be changed to use any e-mail provider—you can just plug in a new one by altering the application configuration file.

For the task sample, you need an extension that will be notified when the Task activity is about to wait at its bookmark. This could write the name of the bookmark and other pertinent information into a database so that a task queue could then be presented to the user. Use the following interface to define this extension (code file 06_WorkflowApplication/SharedInterfaces/ITaskExtension.cs):

```
public interface ITaskExtension
{
    void ExecuteTask(string taskName);
}
```

The task activity can then be updated to notify the task extension that it's executing by modifying the Execute method as follows (code file 06_WorkflowApplication/CustomActivities/Task.cs):

```
protected override void Execute(NativeActivityContext context)
{
    context.CreateBookmark(TaskName.Get(context),
    new BookmarkCallback(OnTaskComplete));
    context.GetExtension<ITaskExtension>().ExecuteTask(TaskName.Get(context));
}
```

The context object passed to the Execute method is queried for the ITaskExtension interface and then the code calls the ExecuteTask method. The WorkflowApplication maintains a collection of extensions, so you can create a class that implements this extension interface, which can then be used to maintain the list of tasks. You could then construct and execute a new workflow, and each task would then notify the extension when it was executed. Some other process might look at the task list and present this to the end user.

To keep things simple in the sample code, you created just one workflow instance. This instance contains a Task activity followed by an If, which outputs a message according to whether the user accepts or rejects the task.

## Putting It All Together

Now you can run, persist, and unload a workflow, and also deliver events into that workflow via bookmarks; the last part reloads the workflow. When using WorkflowApplication, you can call Load and pass through the unique ID of the workflow. Every workflow has a unique ID that can be retrieved from the WorkflowApplication object by calling the Id property. So, in pseudo-code, the workflow-hosting application is as follows (code file 06_WorkflowApplication/Program.cs):

```
WorkflowApplication app = BuildApplication();
Guid id = app.Id;
app.Run();
// wait for a while until a task is created, then reload the workflow
app = BuildApplication();
app.Load(id);
app.ResumeBookmark();
```

The sample code provided is more complex than the preceding because it also includes an implementation of the ITaskExtension interface, but the code follows the earlier pattern. You may notice two calls to the BuildApplication method. This is one used in the code to construct a WorkflowApplication instance and to set up all required properties, such as the InstanceStore and the delegates for Completed and PersistableIdle. After the first call, execute the Run method. This begins execution of a new instance of the workflow.

The second time the application is loaded is after a persistence point, so by that point the workflow has been unloaded; hence, the application instance is also essentially dead. Then construct a new WorkflowApplication instance, but instead of calling Run, call the Load method, which uses the persistence provider to load up an existing instance from the database. This instance is then resumed by calling the ResumeBookmark function.

If you run the example, you see a prompt onscreen. Although that prompt is there, the workflow is persisted and unloaded, and you can check this by running SQL Server Management Studio and executing the command, as shown in Figure 45-13.

![](img/9fdff676649c44eb6299d9627f96c2c3_1476_0.png)

FIGURE 45-13

Workflow instances are stored within the InstancesTable of the System.Activities.DurableInstancing schema. The entry shown in Figure 45-13 is the persisted instance of the workflow running on the authoring machine.

When you continue the workflow will eventually complete, and at that point the workflow will be deleted from the instances table because there’s an option on the instance store exposed as the InstanceCompletionAction, which by default is set to DeleteAll. This ensures that any data stored in the database for a given workflow instance will be deleted after that workflow completes. This is a sensible default because after a workflow completes, you would normally not expect any data to hang around. You can change this option when you define the instance store by setting the instance completion action to DeleteNothing.

If you now continue running the test application and then retry the SQL command from Figure 45-13, the workflow instance has been deleted.

## Hosting WCF Workflows

As previously mentioned there were three ways to host workflows—the last is to use the WorkflowServiceHost class, which exposes a workflow through WCF. One of the major areas that Workflow is destined to be used for is as the backend to WCF services. If you think about what a typical WCF service does, it’s usually a bunch of related methods typically called in some sort of order. The main problem here is that you could call these methods in any order, and usually you need to define the ordering so that, for example, the order details are not uploaded before the order.

With Workflow you can easily expose WCF services that also have a notion of method ordering. The main classes you use here are the Receive and the Send activities. In the code for this example (which is available in the 07.WorkflowAsAServices solution), the scenario used is an estate agent (a Realtor if you’re in the US) who wants to upload information about a property to a website.

You can host workflows using WCF in two ways: either explicitly in your code by constructing an instance of WorkflowServiceHost (much like the regular WCF ServiceHost class). But you can also construct a service as a .xamlx file in which case the workflow will most likely be exposed using IIS or WAS. This option is used in the sample, but it’s worth knowing that you can do this all manually if you need to.

This example also showcases two new features of WF 4.5, the first is that you use a State Machine workflow, and the second is that the implementation of this workflow uses a WCF service contract that has been defined in a contract-first manner. The State Machine workflow type was missing in .NET 4 but has made a welcome return in the latest version of the framework, and it’s a good fit for the example you write here. Figure 45-14 shows an overview of the state-machine that you create in this sample.

![](img/9fdff676649c44eb6299d9627f96c2c3_1477_0.png)

With a state-machine you have a start state, any number of intermediate states, and an optional end state. In addition to the states, there are also transitions, which await an event (typically an activity receiving some input) and then transition the state-machine to another state.

The state-machine works by waiting for a transition activity to complete. This then moves the state-machine into a new state. On entry to a state, you can call an activity, and on exit from a state, you can also execute an activity. The state-machine then waits for one of the transitions to complete and moves into the new state.

In the previous diagram the first state is marked as “Initial State”. That has just one transition that waits for a message to come in over WCF. After this message has been received, the state-machine then
