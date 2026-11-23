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

# Extensions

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
```