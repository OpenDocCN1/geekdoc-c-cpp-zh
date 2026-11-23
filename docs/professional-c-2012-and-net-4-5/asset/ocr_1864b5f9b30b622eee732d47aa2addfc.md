Workflow instances are stored within the InstancesTable of the System.Activities.DurableInstancing schema. The entry shown in Figure 45-13 is the persisted instance of the workflow running on the authoring machine.

When you continue the workflow will eventually complete, and at that point the workflow will be deleted from the instances table because there’s an option on the instance store exposed as the InstanceCompletionAction, which by default is set to DeleteAll. This ensures that any data stored in the database for a given workflow instance will be deleted after that workflow completes. This is a sensible default because after a workflow completes, you would normally not expect any data to hang around. You can change this option when you define the instance store by setting the instance completion action to DeleteNothing.

If you now continue running the test application and then retry the SQL command from Figure 45-13, the workflow instance has been deleted.

# # Hosting WCF Workflows

As previously mentioned there were three ways to host workflows—the last is to use the WorkflowServiceHost class, which exposes a workflow through WCF. One of the major areas that Workflow is destined to be used for is as the backend to WCF services. If you think about what a typical WCF service does, it’s usually a bunch of related methods typically called in some sort of order. The main problem here is that you could call these methods in any order, and usually you need to define the ordering so that, for example, the order details are not uploaded before the order.

With Workflow you can easily expose WCF services that also have a notion of method ordering. The main classes you use here are the Receive and the Send activities. In the code for this example (which is available in the 07.WorkflowAsAServices solution), the scenario used is an estate agent (a Realtor if you’re in the US) who wants to upload information about a property to a website.

You can host workflows using WCF in two ways: either explicitly in your code by constructing an instance of WorkflowServiceHost (much like the regular WCF ServiceHost class). But you can also construct a service as a .xamlx file in which case the workflow will most likely be exposed using IIS or WAS. This option is used in the sample, but it’s worth knowing that you can do this all manually if you need to.

This example also showcases two new features of WF 4.5, the first is that you use a State Machine workflow, and the second is that the implementation of this workflow uses a WCF service contract that has been defined in a contract-first manner. The State Machine workflow type was missing in .NET 4 but has made a welcome return in the latest version of the framework, and it’s a good fit for the example you write here. Figure 45-14 shows an overview of the state-machine that you create in this sample.

![](bbox=[0.58, 0.5, 0.88, 0.76])

With a state-machine you have a start state, any number of intermediate states, and an optional end state. In addition to the states, there are also transitions, which await an event (typically an activity receiving some input) and then transition the state-machine to another state.

The state-machine works by waiting for a transition activity to complete. This then moves the state-machine into a new state. On entry to a state, you can call an activity, and on exit from a state, you can also execute an activity. The state-machine then waits for one of the transitions to complete and moves into the new state.

In the previous diagram the first state is marked as “Initial State”. That has just one transition that waits for a message to come in over WCF. After this message has been received, the state-machine then