
moves to the “Waiting” state, which has two transitions. These map to the two operations that are then available on the WCF interface; either the user can send up details of a room, or they can indicate that the data upload is complete. The WCF service used in this example is modeled as follows (code file 07_WorkflowsAsServices/SharedInfrastructures/IPropertyInformation.cs):

```csharp
[ServiceContract(Namespace="http://www.morganaskimer.com")]
public interface IPropertyInformation
{
    [OperationContract()]
    Guid UploadPropertyInformation(string ownerName, string address, float price);

    [OperationContract(IsOneWay=true)]
    void uploadRoomInformation(Guid propertyId, string roomName, float width,
                               float length);

    [OperationContract(IsOneWay = true)]
    void DetailsComplete(Guid propertyId);
}
```

The UploadPropertyInformation call is the start of the state machine. This effectively creates a new workflow instance, transitions the state machine to the “Waiting” state and then awaits either a call to UploadRoomInformation or DetailsComplete.

To use an existing WCF service contract in WF, you need to display the context menu for a Workflow project and select the Import Service Contract item from the menu. This constructs activities for each operation in the service contract. If you want to see these activities, click the Show All Files toolbar button, and expand the ServiceContracts item for the current project in Visual Studio. This shows the service contract name (in the example, IPropertyInformation), and then shows the activities that were automatically generated, as shown in Figure 45-15.

![](img/9fdff676649c44eb6299d9627f96c2c3_1478_0.png)

This shows that three activities have been created from the service contract, and these are subsequently used in the workflow to implement the service contract.

## Correlation

The other important topic to understand with WCF workflows is how to make a call from the client and that call can find the right workflow instance on the server. If you look at the WCF service interface, you need to make a call to the server to initiate an upload using the UploadPropertyInformation operation. This operation returns a unique ID, and this ID is passed back on the subsequent calls to UploadRoomInformation and DetailsComplete. To do this, Workflow has the concept of Correlation, which, simply put, enables you to use an arbitrary piece of information (or indeed, pieces of information) to route a call to the correct workflow instance. In the first call you return this ID, and as long as you use the same ID on the next call to the workflow, that is enough to find the correct workflow instance to route that message to.

To have correlation work you need two things: a CorrelationHandle and a correlation initializer. The handle is simply a variable that you defined with a suitable scope (that is, outside of all activities that need it). The correlation initializer defines what item(s) are used either in the incoming or outgoing messages to uniquely identify one workflow instance from another.

In the example there is a CorrelationHandle defined as a variable on the root activity in the workflow. Then in the UploadInfo transition, there is a Receive/Send pair. The Receive has its CanCreateInstance property set to True, which tells Workflow that when the client calls the server, it is this operation that is permitted to be first in the chain of execution of a workflow. The Receive activity can read any data from the parameters passed to the service call (and store these away for later in the workflow if appropriate).

The Send activity used here sets up the correlation to the unique ID created within the workflow. In this case it uses an XPath expression, as shown in Figure 45-16, to extract the Guid sent back to the user as the return value of the UploadPropertyInformation method.

![](img/9fdff676649c44eb6299d9627f96c2c3_1479_0.png)

FIGURE 45-16

Now that you have effectively associated the workflow instance with this ID, you can use correlation again to allow subsequent calls to one of the other methods on the service contract, and these can find the right workflow instance as correlation is used here again, in this case to extract a value from the parameters passed to the operation(s) that process data on the server side. This is powerful; in Workflow 3.x you could use only the inbuilt Workflow Instance ID; however, in 4.x you can choose any unique parts of the data to allow a client call to find the right workflow instance.

Similarly, you can correlate on different data during the life of the workflow. So, you might return a Guid from the first call but then return a unique integer key from subsequent method invocations.

## Calling Workflow Services

With a Workflow hosted as a .xamlx file, you need some way to call that workflow. This is the same as calling any standard WCF service in that you need to add a reference to that service. In this case the service is not addressed by a URL that ends in a .svc file, but instead it’s a URL that ends with the .xamlx workflow definition.

The client can’t interact with the service by making WCF calls. The only difference here is that a Workflow won’t accept any call on that WCF interface at all times. The operation(s) that are valid at any specific time are dependent on the state of the workflow. When you initially call the workflow, you use the UploadPropertyInformation call, which due to the receiver of that call having its CanCreateInstance property set to true allows a new workflow instance to be created.

Then you can call either of the other methods on the interface because these are what the workflow instance is now awaiting.

The code download for this example includes a proxy class similar to that created with an add service reference. The author tends to create these in code because the process is more intuitive than using add service reference and also better to support a large development team, where a service interface can often change. Using the method here that change needs to be made only in one place, rather than regenerating multiple service references in multiple projects.

The code then creates an instance of this proxy class as follows:

```
PropertyInformationClient client = new PropertyInformationClient("state");
```

This uses an endpoint defined within the app.config:

```
<endpoint address="http://localhost:13531/StateService.xamlx"
 binding="basicHttpBinding"
 contract="SharedInterfaces.IPropertyInformation"
 name="state"/>
```

Here as you can see the address of the service ends with .xamlx, which indicates that the service is a Workflow rather than a standard WCF service.

## Workflow Versioning

Because a workflow can be persisted and potentially run for a long time, you need a way to change a workflow. For example, consider a workflow that deals with insurance renewals. An instance of this workflow might run for every new policy taken out, and 10 months from the time the policy was taken out it might recapture to then send out a renewal quotation, and, depending on the response from the customer, send out a reminder or two.

Now say that you implement a new customer contact mechanism that enables you to send text messages to inform customers of their renewal. What would you do with all the workflows already in the database?

Before WF 4.5 there were only two options and neither was particularly palatable. The first option was to ignore the change for any existing workflows and implement the change only in new workflow instances. The other was to cancel all existing instances and restart them. Neither of these options are what you would ideally like to do, and WF 4.5 adds a couple of new capabilities that can help in this area.

## Dynamic Update

The Dynamic Update feature enables a persisted workflow instance to be changed to apply some new functionality to that workflow. There are several steps to undertake to update a workflow, which can be broken into two phases.

The first phase prepares to update your persisted workflow. Here you use the new DynamicUpdateServices class by calling the PrepareForUpdate method as shown in the following code. Then you alter the workflow as appropriate, such as adding new activities. The example has a new WriteLine activity and adds this to the end of the current workflow. After all changes have been made, you can then call the CreateUpdateMap method, which returns an instance of the DynamicUpdateDataMap class, which is used when loading existing instances to update them to the new workflow definition (code file 08__DynamicUpdate/Program.cs):

```csharp
Activity workflowDefinition = GetInitialWorkflow();
DynamicUpdateServices.PrepareForUpdate(workflowDefinition);

// Now update the workflow - add in a new activity
Sequence seq = workflowDefinition as Sequence;
seq.Activities.Add(new WriteLine { Text = "Second version of workflow" });

// And then after all the changes, create the map
return DynamicUpdateServices.CreateUpdateMap(workflowDefinition);
```

You can use an update map repeatedly to update workflow instances, which is why the author mentions there are two phases, the second being loading up existing workflows and upgrading them. The following snippet shows how you could load an existing workflow instance and use the upgrade map previously created to update that instance.

```
SqlWorkflowInstanceStore store = new SqlWorkflowInstanceStore();
ConfigurationManager.ConnectionStrings["Db"].ConnectionString);
WorkflowApplicationInstance instance = WorkflowApplication.GetInstance(id, store);
WorkflowApplication app = new WorkflowApplication(GetUpdatedWorkflow());
app.Load(instance, map);
app.Unload();
```

Here the GetUpdatedWorkflow method loads the new workflow definition, and the existing instance data is loaded into this new workflow definition using the map object to indicate how to move persistence data between the existing and new activities. As the workflow persistence data contains only the data and not the workflow definition, upgrading is merely an act to move persistence information between nodes in the workflow.
