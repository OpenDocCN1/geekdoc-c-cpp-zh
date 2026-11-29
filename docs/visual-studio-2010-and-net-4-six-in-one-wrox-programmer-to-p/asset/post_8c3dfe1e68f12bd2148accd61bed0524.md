
![](img/82380937858cf194794c233587bd3c1e_594_0.png)

### FIGURE 11-25: Define the input parameter of the workflow service

![](img/82380937858cf194794c233587bd3c1e_594_1.png)

### FIGURE 11-26: Define the output parameter of the workflow service

The workflow service now can receive input parameters and send back the result. Add an Assign activity between the Receive and Send activities to declare the processing step. Set its To property to result, and its Value property to operand.operand.

This simple service is ready to run! Set Service1.xamlx as the start page and run the project by pressing Ctrl+F5. The WCF Test Client application starts. Double-click on the GetSquare method in the tree view, specify an operand value (let’s say 123), and click the Invoke button. The Response pane displays the result. Figure 11-27 shows the XML request and response data.

![](img/82380937858cf194794c233587bd3c1e_594_2.png)

### FIGURE 11-27: The WCF Test Client in action

## Using WorkflowServiceHost

In many cases, you may host workflow services in your special web applications, maybe in Windows services. You are not obliged to use the WCF Workflow Service Application template. You can place the workflow services in any other kind of host applications.

WF 4.0 provides you the WorkflowServiceHost class in the System.ServiceModel.Activities namespace so that you can easily exploit your workflows through web service interfaces. WCF workflow services also utilize WorkflowServiceHost.

In this section, you will learn how to use WorkflowServiceHost. Instead of creating an application from scratch, you will examine a reusable sample named DomainNameWorkflowWithHost. As you may guess from the name, this sample is a modified version of the DomainNameWorkflowTracking application, and you can find this project in the source code that you can download from this book’s companion website (www.wrox.com). The application modifies the original workflow so that instead of manual domain name request approval, it uses a web service. This web service will be hosted by the same client application that is used to create requests.

Start Visual Studio 2010 with Administrator privileges (that is, using the “Run as administrator” command).

> Because of the enhanced security in Windows Vista and Windows 7, your application might not work. The workflow may generate an exception that indicates you do not have access to the specified port. You have two alternatives to resolve this situation. First, you can run Visual Studio with administrative privileges. Second, you can grant your Windows login access to the desired ports. To do this, start a command window with administrator privileges and execute the following command.
>
> netsh http add urlacl url=http://+:8765/ users=Domain\UserName
>
> The 8765 port here is the one used in this sample application.

## Changing the Main Workflow

The domain name request workflow is defined in the ProcessDomainNameRequest activity. The previous version of this workflow had the four activities in a sequence:

```csharp
public ProcessDomainNameRequest()
{
    // ...
    Implementation =
    () =>
    new Sequence
    {
        DisplayName = "Process Domain Name Request",
        Variables = { ... },
        Activities =
        {
            new CreateDomainNameRequest ( ... ),
            new InvokeMethod { ... },
            new WaitForApproval ( ... ),
            new InvokeMethod ( ... )
        }
    };
}
```

The WaitForApproval activity was used to wait while the user approves the request. This activity has been replaced to send a message to the hosted workflow that processes the request and sends back the approval message. Listing 11-18 shows how the ProcessDomainNameRequest class has been changed.

### LISTING 11-18: ProcessDomainNameRequest.cs (extract)

```csharp
using System;
using System.Activities;
using System.Activities.Statements;
using System.ServiceModel;
using System.ServiceModel.Activities;

namespace RequestClient.Activities
{
    public sealed class ProcessDomainNameRequest: Activity
    {
        public InArgument<string> DomainName { get; set; }
        public ProcessDomainNameRequest()
        {
            var request = new Variable<DNRequest>("<request>");
            var status = new Variable<string>("<status>");
            {
                OperationName = "Approve",
                ServiceContractName = "ApproveDNRequest",
                Content = new SendParametersContent
                {
                    Parameters =
                    {
                        { "request", new InArgument<DNRequest>(ctx => request.Get(ctx)) }
                    },
                },
                EndpointAddress = new InArgument<Uri>
                (env => new Uri("http://localhost:8765/ApproveDNRequest")),
                Endpoint = new Endpoint
                {
                    Binding = new BasicHttpBinding()
                }
            }; // Define the SendRequest workflow
            Implementation =
            =>
            new Sequence
            {
                DisplayName = "Process Domain Name Request",
                Variables = { request, status },
                Activities = {
                    // -- Not changed, body omitted for clarity
                    new CreateDomainNameRequest ( ... ),
                    // -- Not changed, body omitted for clarity
                    new InvokeMethod ( ... ),
                    // -- WaitForApproval removed
                    new CorrelationScope
                    {
                        Body = new Sequence
                        {
                            Activities =
                            {
                                send,
                                new ReceiveReply
                                {
                                    Request = send,
                                    Content = new ReceiveParametersContent
                                    {
                                        Parameters = {("status", new OutArgument<string>(status))}
                                    }
                                }
                            },
                            // -- Not changed, body omitted for clarity
                            new InvokeMethod ( ... )
                        }
                    },
                }
            };
        }
    }
}
```

Code file [ProcessDomainNameRequest.cs] available for download at Wrox.com

The WaitForApproval activity has been replaced with a CorrelationScope activity. It sends a message defined in the send activity, and waits while the correlated response comes back from the approval workflow. Then, it puts the value of the "status" element of the response into the status workflow variable (it is used by subsequent activities).

The request message is defined by a Send activity. It is instantiated before the Implementation part of the workflow, because it must be passed to be the first activity in the sequence of the CorrelationScope. The ServiceContractName and the OperationName specified here must be exactly the same as used at the service side (examined in more detail later) so that the service can understand the message. The requested domain name is passed in the "request" message parameter (its value is taken from the request variable).

The Send activity sets up the service endpoint address and the bindings to access the approval service.

## The Approval Workflow

The WorkflowServiceHost will host the ApprovementWorkflow activity that listens to incoming requests, makes the decision about approving or denying the domain name, and sends back the result in a message. Listing 11-19 shows the source code of this activity.

### LISTING 11-19: ApprovementWorkflow.cs

```csharp
using System;
using System.Activities;
using System.Activities.Statements;
using System.ServiceModel.Activities;

namespace RequestClient.Activities
{
    public class ApprovementWorkflow: Activity
    {
        public ApprovementWorkflow()
        {
            var request = new Variable<InArgument<DNRequest>>("*request*");
            var status = new Variable<string>("status");
            var receive = new Receive
            {
                OperationName = "Approve",
                ServiceContractName = "ApproveDNRequest",
                CanCreateInstance = true,
                Content = new ReceiveParametersContent
                Parameters = ({"request", new OutArgument<DNRequest>(request)} )
            };

            Implementation =
            () =>
            new Sequence
            {
                DisplayName = "Approvement Workflow",
                Variables = { request, status },
                Activities =
                {
                    receive,
                    new Delay ( Duration = TimeSpan.FromSeconds(10) ),
                    new ApproveDomainNameRequest
                    {
                        Request = new InArgument<DNRequest>(ctx => request.Get(ctx)),
                        Status = new OutArgument<string>(ctx => status.Get(ctx))
                    },
                    new SendReply
                    {
                        Request = receive,
                        Content = new SendParametersContent
                    }
                }
            };
        }
    }
}
```

