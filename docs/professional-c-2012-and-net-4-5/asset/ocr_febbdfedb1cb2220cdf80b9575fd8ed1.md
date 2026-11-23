# Delay Activity

Business processes often need to wait for a period before completing. Consider using a workflow for expense approval. Your workflow then send an e-mail to your immediate manager asking him to approve your expense claim. The workflow then enters a waiting state in which it waits for approval (or horror of horrors, rejection). But it would also be nice to define a timeout so that if no response is returned within, say, one day, the expense claim is then routed to the next manager up the chain of command.

The Delay activity can form part of this scenario. (The other part is the Pick activity defined in the next section.) Its job is to wait for a predefined time before continuing execution of the workflow.

The Delay activity contains a Duration property, which can be set to a discrete TimeSpan value, but because it is defined as an expression, this value could be linked to a variable within the workflow or computed from some other values as required.

When a workflow is executed, it enters an Idle state, in which it runs a Delay activity. Workflows that are idle are candidates for persistence—this is where the workflow instance data is stored within a persistent medium (such as an SQL Server database), and the workflow can then be unloaded from memory. This conserves system resources because only running workflows need to be in memory at any given time. Any workflows delayed will be persisted to disk.

# Pick Activity

A common programming construct is to wait for one of a set of possible events—one example of this is the WaitAny method of the WaitHandle class in the System.Threading namespace. The Pick activity is the way to do this in a workflow because it can define any number of branches, and each branch can wait for a trigger action to occur before running. After a trigger has been fired, the other activities within that branch execute.

As a concrete example, consider the expense claims procedure outlined in the previous section. Here, you have a Pick activity with three branches: one to deal with accepted claims, one to deal with rejected claims, and a third to deal with a timeout.

The example is available in the 03_PickDemo code in the download. This contains a sample workflow consisting of a Pick activity and three branches. When it is run, you are prompted to accept or reject the claim. If 10 seconds or more elapses, it closes this prompt and runs the delay branch instead.

In the example, the DisplayPrompt activity is used as the first activity in the workflow. This calls a method defined on an interface that would prompt the manager for approval or rejection. Because this functionality is defined as an interface, the prompt could be an e-mail, an IM message, or any other manner of notifying your manager that an expense claim needs to be processed. The workflow then executes the Pick, which awaits input from this external interface (either an approval or a rejection) and also waits on a delay.

When the pick executes, it effectively queues a wait on the first activity in each branch, and when one event is triggered, this cancels all other waiting events and then processes the rest of the branch where the event was raised. So, in the instance in which the expense report is approved, the WaitForAccept activity completes, and then the next action is to write out a confirmation message. If, however, your manager rejects the claim, the WaitForReject activity completes, and in the example this then outputs a rejection message.

Lastly, if neither the WaitForAccept nor WaitForReject activities completes, the WaitForTimeout ultimately completes after its delay expires, and the expense report could then be routed to another manager—potentially looking up that person in Active Directory. In the example, a dialog displays to the user when the DisplayPrompt activity executes, so if the delay executes, you also need to close the dialog, which is the purpose of the activity named ClosePrompt in Figure 45-57.