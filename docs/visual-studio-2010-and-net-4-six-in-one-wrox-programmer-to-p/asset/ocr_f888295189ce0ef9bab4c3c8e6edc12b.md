# LISTING 11-19 (continued)

```
{
   Parameters = { ("status", new InArgument<string>(status)) }
   )
   )
   )
   )
   )
   )
}
```

Code file [ApprovalWorkflow.cs] available for download at Wrox.com

Here, a Receive activity is instantiated that sets up its ServiceContractName name and OperationName properties to the same as used by the Send activity in Listing 11-18. The CanCreateInstance property is set to true, indicating that a new workflow instance is created to process the message if the message does not correlate to an existing workflow instance. These settings provide that the approval workflow receives the message sent by the client. It extracts the “request” message parameter and puts it into the request variable.

The workflow is simple. After it receives the request message, it delays for 10 seconds, emulating a long process. Then the ApproveDomainNameRequest activity is invoked to approve or deny the domain name. The result is sent back to the caller by the SendReply activity.

You can see that SendReply sets its Request property to the message received. It is the key of the correlation mechanism. When sending the response message back to the caller, SendReply extracts the correlation information from the received message and puts it into the response. The caller side will use this information to correlate the appropriate request with the matching response.

You can also see that the Receive activity does not specify either a service endpoint address or a binding. The activity obtains these settings from the hosting WorkflowServiceHost instance.

The ApproveDomainNameRequest's logic is very simple. It approves all domain names ending with “.org” and denies any other requests. Listing 11-20 shows the source code of this activity.

# LISTING 11-20: ApproveDomainNameRequest.cs

```
using System.Activities;
using System.Activities.Tracking;
using System.Linq;

namespace RequestClient.Activities
{
   class ApproveDomainNameRequest : CodeActivity
   {
      public InArgument<DNRequest> Request { get; set; }
      public OutArgument<string> Status { get; set; }

      protected override void Execute(CodeActivityContext context)
```