Each state consists of a number of subworkflows, each of which has an event-driven activity at the start and then any number of other activities that form the processing code within the state. In Figure 57-16, there is a HandleExternalEventActivity at the start that awaits the entry of the PIN. This is then checked, and if it is valid, the workflow transitions to the ClosedUnlocked state.

The ClosedUnlocked state consists of two workflows — one that responds to the door open event, which transitions the workflow to the OpenUnlocked state, and another that contains a delay timer that is used to change state to closedLocked. A state-driven activity works in a similar manner to the ListenActivity shown earlier in the chapter — the state consists of a number of event-driven workflows, and on arrival of an event, just one of the workflows will execute.

To support the workflow, you need to be able to raise events in the system to affect the state changes. This is done by using an interface and an implementation of that interface; this pair of objects is termed an external service. The interface used for this state machine is described later in the chapter.

The code for the state machine example is available in the 04_StateMachine solution. This also includes a user interface in which you can enter a PIN and gain access to the building through one of two doors.

# Passing Parameters to a Workflow

A typical workflow requires some data in order to execute. This could be an order ID for an order-processing workflow, a customer account ID for a payment-processing workflow, or any other items of data necessary.

The parameter-passing mechanism for workflows is somewhat different from that of standard .NET classes, in which you typically pass parameters in a method call. For a workflow, you pass parameters by storing those parameters in a dictionary of name-value pairs, and when you construct the workflow, you pass through this dictionary.

When WF schedules the workflow for execution, it uses these name-value pairs to set public properties on the workflow instance. Each parameter name is checked against the public properties of the workflow, and if a match is found, the property setter is called and the value of the parameter is passed to this setter. If you add a name-value pair to the dictionary where the name does not correspond to a property on the workflow, an exception will be thrown when you try to construct that workflow.

As an example, consider the following workflow, which defines the OrderID property as an integer:

```
public class OrderProcessingWorkflow: SequentialWorkflowActivity
{
    public int OrderID
    {
        get { return _orderID; }
        set { _orderID = value; }
    }

    private int _orderID;
}
```

The following snippet shows how you can pass the order ID parameter into an instance of this workflow:

```
WorkflowRuntime runtime = new WorkflowRuntime();

Dictionary<string,object> parms = new Dictionary<string,object>();
parms.Add("OrderID", 12345);

WorkflowInstance instance = runtime.CreateWorkflow(typeof(OrderProcessingWorkflow), parms);
instance.Start();

. Other code
```