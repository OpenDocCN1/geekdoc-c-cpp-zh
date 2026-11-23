
The If activity shown in Figure 44-4 also includes a glyph indicating that the Condition property needs to be defined. This condition is evaluated when the activity is executed; if it returns True, the Then branch will execute, otherwise the Else branch will be called.

The Condition property is an expression that evaluates to a Boolean value, so you can include any expression here that is valid.

Workflow 4 includes an expression engine that uses Visual Basic syntax. This might seem strange to a C# programmer, as VB is significantly different from C#. Unfortunately, that is the way it is at the moment, so to use the built-in activities you'll have to learn enough VB to get by. Just remember to be extremely verbose and leave off any semicolons and you'll be OK.

An expression can reference any variables defined in the workflow and also access many static classes available in the .NET Framework. So you could, for example, define an expression based on the Environment.Is64BitOperatingSystem value, if that was crucial to some part of your workflow. Naturally, you can define arguments that are passed into the workflow and that can then be evaluated by an expression inside an If activity. We'll cover arguments and variables later in the chapter.

## InvokeMethod Activity

This is one of the most useful activities in the box, as it allows you to execute code that already exists and effectively wrap that code within the execution semantics of a workflow.

It's typical to have a lot of preexisting code, and this activity allows you to call that code directly from within a workflow.

There are two ways that you can use InvokeMethod to call code; which method you use depends on whether you wish to call a static method or an instance method. If you're calling a static method, you need to define the TargetType and the MethodName parameters. However if you're calling an instance method, then the TargetObject and MethodName properties are used, and in this instance the TargetObject could be created inline, or it could be a value defined somewhere within the workflow itself. The example code in the 02_ParallelExecution sample shows both modes of using the InvokeMethod activity.

If you need to pass arguments to the method you're invoking, you can define these using the Parameters collection. The order of the parameters in the collection must match the order of the parameters to the method. In addition, there is a Result property that is set to the return value of the function call. You can bind this to a variable within the workflow in order to use the value as appropriate.

## Parallel Activity

The Parallel activity is rather poorly named because, at first sight, you might think that on a multiprocessor machine this activity would schedule its children in true parallel; however, that isn't the case apart from some special circumstances.

After you drop a Parallel activity onto the design surface, you can then drop in other subordinate activities, as shown in Figure 44-5.

![](img/70ec1e507fa16a933b9a183760a019c9_1374_0.png)

FIGURE 44-5

These child activities can be singular activities, as in Figure 44-5, or they can form a composite activity, such as a Sequence or another Parallel activity.

At runtime, the Parallel activity schedules each immediate child for execution. The underlying runtime execution engine will then schedule these children in a FIFO (first in, first out) manner, thereby providing the illusion of parallel execution; however, they run only on a single thread.

To include true parallel execution, the activities you drop into the Parallel activity must be derived from the AsyncCodeActivity class. The sample code in 02_ParallelExecution includes an example that shows how to asynchronously process code within two branches of a Parallel activity. Figure 44-6 shows the use of two InvokeMethod activities within a Parallel activity.

![](img/70ec1e507fa16a933b9a183760a019c9_1375_0.png)

FIGURE 44-6

The InvokeMethod activities used here call two simple methods, DoJob1 and DoJob2, which sleep for two and three seconds, respectively. In order to run these methods asynchronously, there is one final change that is needed. The InvokeMethod activity has a Boolean RunAsynchronously property that defaults to False. Setting this in the UI to True then calls the target method asynchronously, thereby allowing the Parallel activity to execute more than one activity at the same time. With a uni-processor machine, two threads will execute, but the methods will still run sequentially. However, on a multi-core machine, both methods may well be scheduled on different cores, thereby providing true parallel execution. If you are creating your own activities, it is worthwhile creating these as asynchronous activities, as then the end user can get the benefits of true parallel execution.

## Delay Activity

Business processes often need to wait for a period before completing. Consider using a workflow for expense approval. Your workflow might send an e-mail to your immediate manager asking him or her to approve your expense claim. The workflow then enters a waiting state where it waits for approval (or, horror of horrors, rejection); but it would also be nice to define a timeout so that if no response is returned within, say, one day, the expense claim is then routed to the next manager up the chain of command.

The Delay activity can form part of this scenario (the other part is the Pick activity defined in the next section). Its job is to wait for a predefined time before continuing execution of the workflow.

The Delay activity contains a Duration property, which can be set to a discrete TimeSpan value, but, as it is defined as an expression, this value could be linked to a variable within the workflow or computed from some other values as required.

When a workflow is executed, it enters an idle state in which it runs a Delay activity. Workflows that are idle are candidates for persistence — this is where the workflow instance data is stored within a persistent medium (such as a SQL Server database), and the workflow itself can then be unloaded from memory. This conserves system resources, as only running workflows need to be in memory at any given time. Any workflows that are delayed will be persisted to disk.

## Pick Activity

A common programming construct is to wait for one of a set of possible events — one example of this is the WaitAny method of the WaitHandle class in the System.Threading namespace. The Pick activity is the way to do this in a workflow because it can define any number of branches, and each branch can wait for a trigger action to occur before running. Once a trigger has been fired, the other activities within that branch execute.

As a concrete example, consider the expense claims procedure outlined in the previous section. Here, we'll have a Pick activity with three branches — one to deal with accepted claims, one to deal with rejected claims, and a third to deal with a timeout.

The example is available in the 03_PickDemo code in the download. This contains a sample workflow consisting of a Pick activity and three branches. When it is run, you are prompted to accept or reject the claim. If 10 seconds or more elapses, it'll close this prompt and run the delay branch instead.

In the example, the DisplayPrompt activity is used as the first activity in the workflow. This calls a method defined on an interface that would prompt the manager for approval or rejection. Because this functionality is defined as an interface, the prompt could be an e-mail, an IM message, or any other manner of notifying your manager that an expense claim needs to be processed. The workflow then executes the Pick, which awaits input from this external interface (either an approval or a rejection) and also waits on a delay.

When the pick executes, it effectively queues a wait on the first activity in each branch, and when one event is triggered, this cancels all other waiting events and then processes the rest of the branch where the event was raised. So, in the instance where the expense report is approved, the WaitForAccept activity completes and then the next action is to write out a confirmation message. If, however, your manager rejects your claim, the WaitForReject activity completes, and in the example this then outputs a rejection message.

Lastly, if neither the WaitForAccept nor WaitForReject activities completes, the WaitForTimeout activity ultimately completes after its delay expires, and the expense report could then be routed to another manager — potentially looking up that person in Active Directory. In the example, a dialog is displayed to the user when the DisplayPrompt activity is executed, so if the delay executes, you also need to close the dialog, which is the purpose of the activity named ClosePrompt in Figure 44-7.

![](img/70ec1e507fa16a933b9a183760a019c9_1376_0.png)
