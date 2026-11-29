
{
    public sealed class CreateDomainNameRequest: CodeActivity
    {
        public InArgument<string> DomainName { get; set; }
        public OutArgument<DNRequest> Request { get; set; }

        protected override void Execute(CodeActivityContext context)
        {
            using (var dataContext = new DomainNameDataEntities())
            {
                var request = new DNRequest
                {
                    WorkflowID = context.WorkflowInstanceId,
                    RequestedName = DomainName.Get(context),
                    Status = "New"
                };
                dataContext.AddToDNRequest(request);
                dataContext.SaveChanges();
                Request.Set(context, request);
            }
        }
    }
}

Code file [CreateDomainNameRequest.cs] available for download at Wrox.com

This activity is a CodeActivity, and its Execute method does the job. It accepts an input argument with DomainName of the requested domain, and it returns back a DNRequest entity representing the request. The record is created and stored with the Entity Framework 4.0, where the related data context and the DNRequest entity are defined in DNRequest.edmx.

There is an especially important code line in Listing 11-12:

```
WorkflowID = context.WorkflowInstanceId
```

It saves the identifier of the current workflow instance into the WorkflowID field of the DNRequest record. The instance identifier is a GUID, and, later in this example, it will be used to resume the appropriate workflow instance when someone approves or denies the domain name request.

## Communicating with the Host Application

Two steps in the workflow are simple InvokeMethod activities that update the user interface. The first is run as soon as the request is queued; the second, when it is approved or denied. The workflow somehow must communicate with the UI. It sounds easy, but there are two issues to solve:

- The workflow instance must know the main window of the application (that is a singleton) in order to communicate with it.
- Any UI updates should happen in the UI thread.

There are several alternatives for solving the first issue. In this example, this is done by a static class named RequestClientProxy that forwards requests to the main application window. Listing 11-13 shows the implementation of this class.

```
LISTING 11-13: RequestClientProxy.cs
using DomainNameDAL;
namespace RequestClient
{
    public static class RequestClientProxy
    {
        public static MainWindow AppInstance { get; set; }
        public static void AddDNRequestToList(DNRequest request)
        {
            AppInstance.AddDNRequestToList(request);
        }
        public static void UpdateDNRequest(int requestId, string status)
        {
            AppInstance.UpdateDNRequest(requestId, status);
        }
    }
}
```

Code file [RequestClientProxy.cs] available for download at Wrox.com

As you can see, the AppInstance property of this class accepts an instance of the main window, and both method calls (AddDNRequestToList and UpdateDNRequest) are forwarded to that instance. The following extract from MainWindow.xaml.cs shows how these methods are implemented:

```
public partial class MainWindow
{
    public ObservableCollection<DNRequest> Requests { get; set; }
    // ...
    private void Window_Loaded(object sender, RoutedEventArgs e)
    {
        // ...
        RequestClientProxy.AppInstance = this;
        // ...
    }
    public void AddDNRequestToList(DNRequest request)
    {
        Dispatcher.BeginInvoke(
            new Action(() => Requests.Add(request)));
    }
    public void UpdateDNRequest(int requestId, string status)
    {
        Dispatcher.BeginInvoke(new Action(
            () =>
            {
                for (var i = 0; i < Requests.Count; i++)
                {
                    if (Requests[i].RequestID != requestId) continue;
                    var request = Requests[i];
                    request.Status = status;
                    Requests[i] = request;
                    RequestList.SelectedIndex = i;
                    RequestList.Focus();
                    break;
                }
            }));
    }
    // ...
}
```

The Window_Loaded event handler method sets the AppInstance property of the RequestClientProxy to the window instance created by the application. The methods updating the UI use the Dispatcher.BeginInvoke method, because the AddDNRequestToList and UpdateDNRequest methods are called from the threads of the workflow instances and not from the UI thread.

## Suspending the Workflow Instance

The most exciting part of the workflow is where its execution is suspended unless the appropriate user makes the decision about the requested domain name. In a simple application, you could implement it as a method call that is blocked until the user specifies the required input. But in the world of workflows, that’s an impure solution.

This request workflow simply suspends the workflow instance, sweeps it out from memory, and releases resources held by the instance — and, of course, persists the workflow so that it could be resumed later. This step in the instance is defined with the WaitForApproval custom activity:

```
new WaitForApproval
{
    BookmarkName = "ApproveRequest",
    Status = new OutArgument<string>(ctx => status.Get(ctx))
}
```

Suspending and resuming a workflow instance is done with a concept called a bookmark. A bookmark is a point in the workflow to remember. The WaitForApproval activity allows the workflow developer to set the name of this bookmark (bookmarkName property). However, it could even be hard-coded into the activity. The Status output argument will retrieve the expected user input when that is provided and the workflow is resumed.

Listing 11-14 shows the definition of WaitForApproval.

```
using System.Activities;
namespace RequestClient.Activities
{
    public class WaitForApproval : NativeActivity
    {
        public string BookmarkName { get; set; }
        public OutArgument<string> Status { get; set; }
        protected override void Execute(NativeActivityContext context)
        {
            context.CreateBookmark(BookmarkName,
                (ctx, bookmark, obj) => Status.Set(ctx, obj.ToString()));
        }
        protected override bool CanInduceIdle { get { return true; } }
    }
}
```

This simple definition does a lot behind the scenes. The CanInduceIdle property's value is set to true. This setting is very important, because it allows the workflow to enter the idle state while waiting for the bookmark to resume.

The Execute method calls the context's CreateBookmark method, passing the bookmark name and a delegate to call when the bookmark is resumed. This delegate — here it is implemented with a lambda expression — accepts three parameters. The first, ctx, is a NativeActivityContext. Bookmark is a bookmark object (not used here), and obj is an object representing the user input. When the workflow is resumed, the input provided by the user is passed and here the delegate receives it in obj. As you can see, this object is simply stored into the output parameter of this activity.

## Configuring SqlWorkflowInstanceStore

Executing the WaitForApproval method causes the workflow instance not only to be suspended, but also persisted. This is done with the SqlWorkflowInstanceStore object that is a special built-in workflow extension. (You can look at it as a plug-in component for the workflow.) Activities can check if a certain extension is assigned with the workflow, and they can use the services of the extensions.

SqlWorkflowInstanceStore is derived from InstanceStore defined in the System.Runtime.DurableInstancing namespace. You can derive your own persistence class from InstanceStore to save the workflow state to another durable storage (for example, into an XML file).

The following extract from MainWindow.xaml.cs shows how the InstanceStore is prepared, configured, and used:
