
an expression inside an If activity. Arguments and variables are covered in the section, “Arguments and Variables.”

## InvokeMethod Activity

This is one of the most useful activities in the box because it enables you to execute code that already exists and effectively wrap that code within the execution semantics of a workflow. It’s typical to have a lot of preexisting code, and this activity enables you to call that directly from within a workflow.

There are two ways that you can use InvokeMethod to call code; which method you use depends on whether you want to call a static method or an instance method. If you call a static method, you need to define the TargetType and the MethodName properties. However if you call an instance method, the TargetObject and MethodName properties are used. In this instance the TargetObject could be created inline, or it could be a variable defined somewhere within the workflow. The example code in the 02-ParallelExecution sample shows both modes to use the InvokeMethod activity.

If you need to pass arguments to the method you’re invoking, you can define these using the Parameters collection. The order of the parameters in the collection must match the order of the parameters to the method. In addition, there is a Result property set to the return value of the function call. You can bind this to a variable within the workflow to use the value as appropriate.

## Parallel Activity

The Parallel activity is rather poorly named because, at first sight, you might think that on a multiprocessor machine this activity would schedule its children in true parallel; however, that isn’t the case apart from some special circumstances.

![](img/9fdff676649c44eb6299d9627f96c2c3_1464_0.png)

After you drop a Parallel activity onto the design surface, you can then drop in other subordinate activities, as shown in Figure 45-5.

These child activities can be sequential activities, as in Figure 45-5, or they can form a composite activity, such as a Sequence or another Parallel activity.

At runtime, the Parallel activity schedules each immediate child for execution. The underlying runtime engine then schedules these children in a first in, first out (FIFO) manner, thereby providing the illusion of parallel execution; however, they run only on a single thread.

To include true parallel execution, the activities you drop into the Parallel activity must be derived from the AsyncCodeActivity class. The sample code in 02_ParallelExecution includes an example that shows how to asynchronously process code within two branches of a Parallel activity. Figure 45-6 shows an example of InvokeMethod activities within a Parallel activity.

![](img/9fdff676649c44eb6299d9627f96c2c3_1464_1.png)

A Parallel activity.

The InvokeMethod activities used here call two simple methods, DoJob1 and DoJob2, which sleep for 2 and 3 seconds, respectively. To run these methods asynchronously, there is one final change needed. The InvokeMethod activity has a Boolean RunAsynchronously property that defaults to False. Setting this in the UI to True then calls the target method asynchronously, thereby enabling the Parallel activity to execute more than one activity at the same time. With a uniprocessor machine, two threads can execute, giving the illusion of simultaneous execution; however, on a multiprocessor machine, these threads may be scheduled on different cores, thereby providing true parallel execution. If you create your own activities, it is worthwhile creating these as asynchronous activities because then the end user can get the benefits of true parallel execution.

## Delay Activity

Business processes often need to wait for a period before completing. Consider using a workflow for expense approval. Your workflow then send an e-mail to your immediate manager asking him to approve your expense claim. The workflow then enters a waiting state in which it waits for approval (or horror of horrors, rejection). But it would also be nice to define a timeout so that if no response is returned within, say, one day, the expense claim is then routed to the next manager up the chain of command.

The Delay activity can form part of this scenario. (The other part is the Pick activity defined in the next section.) Its job is to wait for a predefined time before continuing execution of the workflow.

The Delay activity contains a Duration property, which can be set to a discrete TimeSpan value, but because it is defined as an expression, this value could be linked to a variable within the workflow or computed from some other values as required.

When a workflow is executed, it enters an Idle state, in which it runs a Delay activity. Workflows that are idle are candidates for persistence—this is where the workflow instance data is stored within a persistent medium (such as an SQL Server database), and the workflow can then be unloaded from memory. This conserves system resources because only running workflows need to be in memory at any given time. Any workflows delayed will be persisted to disk.

## Pick Activity

A common programming construct is to wait for one of a set of possible events—one example of this is the WaitAny method of the WaitHandle class in the System.Threading namespace. The Pick activity is the way to do this in a workflow because it can define any number of branches, and each branch can wait for a trigger action to occur before running. After a trigger has been fired, the other activities within that branch execute.

As a concrete example, consider the expense claims procedure outlined in the previous section. Here, you have a Pick activity with three branches: one to deal with accepted claims, one to deal with rejected claims, and a third to deal with a timeout.

The example is available in the 03_PickDemo code in the download. This contains a sample workflow consisting of a Pick activity and three branches. When it is run, you are prompted to accept or reject the claim. If 10 seconds or more elapses, it closes this prompt and runs the delay branch instead.

In the example, the DisplayPrompt activity is used as the first activity in the workflow. This calls a method defined on an interface that would prompt the manager for approval or rejection. Because this functionality is defined as an interface, the prompt could be an e-mail, an IM message, or any other manner of notifying your manager that an expense claim needs to be processed. The workflow then executes the Pick, which awaits input from this external interface (either an approval or a rejection) and also waits on a delay.

When the pick executes, it effectively queues a wait on the first activity in each branch, and when one event is triggered, this cancels all other waiting events and then processes the rest of the branch where the event was raised. So, in the instance in which the expense report is approved, the WaitForAccept activity completes, and then the next action is to write out a confirmation message. If, however, your manager rejects the claim, the WaitForReject activity completes, and in the example this then outputs a rejection message.

Lastly, if neither the WaitForAccept nor WaitForReject activities completes, the WaitForTimeout ultimately completes after its delay expires, and the expense report could then be routed to another manager—potentially looking up that person in Active Directory. In the example, a dialog displays to the user when the DisplayPrompt activity executes, so if the delay executes, you also need to close the dialog, which is the purpose of the activity named ClosePrompt in Figure 45-7.

![](img/9fdff676649c44eb6299d9627f96c2c3_1466_0.png)

## FIGURE 45-7

Some concepts used in that example have not been covered yet—such as how to write custom activities or waiting on external events; however, these topics are covered in the section, “Custom Activities.”

## CUSTOM ACTIVITIES

So far, you have used activities defined within the System.Activities namespace. In this section, you learn how to create custom activities and extend these activities to provide a good user experience at both design time and runtime.

To begin, you create a DebugWrite activity that can be used to output a line of text to the console in debug builds. Although this is a trivial example, it will be expanded to show the full gamut of options available for custom activities using this example. When creating custom activities, you can simply construct a class within a workflow project; however, it is preferable to construct your custom activities inside a separate assembly because then your activities will be reusable. For this reason, you should create a simple class library project to contain your custom activities within. The code for this example is available in the 04_CustomActivities project.

A simple activity, such as the DebugWrite activity, will be derived directly from the CodeActivity base class. The following code shows a constructed activity class and defines a Message property that displays when the activity executes (code file 04_CustomActivities/Activities/DebugWrite.cs):

```
using System;
using System.Activities;
using System.Diagnostics;
namespace Activities
{
    public class DebugWrite : CodeActivity
    {
        [Description("The message output to the debug stream")]
```
