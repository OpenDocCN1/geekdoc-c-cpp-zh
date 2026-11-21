
## Asynchronicity and scalability

Asynchronicity is a powerful concept that you need to understand if you’re building large-scale solutions such as enterprise web applications and services. A web server typically has limited resources for handling requests from potentially very large audience, each member of which expects his or her requests to be handled quickly. In many cases, a user request can invoke a series of operations that individually can take significant time (perhaps as much as a second or two). Consider an e-commerce system in which a user is querying the product catalog or placing an order, for example. Both of these operations typically involve reading and writing data held in a database that might be managed by a database server remote from the web server. Many web servers can support only a limited number of concurrent connections, and if the thread associated with a connection is waiting for an I/O operation to complete, that connection is effectively blocked. If the thread creates a separate task to handle the I/O asynchronously, then the thread can be released and the connection recycled for another user. This approach is far more scalable than implementing such operations synchronously.

For an example and a detailed explanation of why performing synchronous I/O is bad in this situation, read about the Synchronous I/O anti-pattern in the public Microsoft Patterns & Practices Git repository at https://github.com/mspnp/performance-optimization/tree/master/SynchronousIO.

## Implementing asynchronous methods

An asynchronous method is one that does not block the current thread on which it starts to run. When an application invokes an asynchronous method, an implied contract expects the method to return control to the calling environment quite quickly and to perform its work on a separate thread. The definition of quitting is not a mathematically defined quantity, but the expectation is that if an asynchronous method performs an operation that might cause a noticeable delay to the caller, it should do so by using a background thread, enabling the caller to continue running on the current thread. This process sounds complicated, and indeed in earlier versions of .NET, it was. However, C# now provides the async method modifier and the await operator, which abstract much of this complexity to the compiler —meaning that (most of the time) you no longer have to concern yourself with the intricacies of multithreading.

## Defining asynchronous methods: the problem

You’ve already seen how you can implement concurrent operations by using Task objects. To quickly recap, when you initiate a task by using the Start or Run method of the Task type, the common language runtime (CLR) uses its own scheduling algorithm to allocate the task to a thread and run this thread at a time convenient to the operating system when sufficient resources are available. This approach frees your code from the requirement to recognize and manage the workload of your computer. If you need to perform another operation when a specific task completes, you have the following choices:

- You can manually wait for the task to finish by using one of the Wait methods exposed by the Task type. You can then initiate the new operation, possibly by defining another task.

- You can define a continuation. A continuation simply specifies an operation to be performed when a given task completes. The .NET runtime automatically executes the continuation operation as a task that it schedules when the original task finishes. The continuation reuses the same thread as the original task.

However, even though the Task type provides a convenient generalization of an operation, you still often have to write painfully awkward code to solve some of the common problems that developers encounter when using a background thread. For example, suppose that you define the following method, which performs a series of long-running operations that must run in a serial manner and then displays a message in a TextBox control on the screen:

```
private void slowMethod()
{
    doFirstLongRunningOperation();
    doSecondLongRunningOperation();
    doThirdLongRunningOperation();
    message.Text = "Processing Completed";
}
```

```
private void doFirstLongRunningOperation()
{
    ...
}
```

```
private void doSecondLongRunningOperation()
{
    ...
}
```

```
private void doThirdLongRunningOperation()
{
    ...
}
```

If you invoke slowMethod from a piece of user interface code (such as the Click event handler for a button control), the user interface will become unresponsive until this method completes. You can make the slowMethod method more responsive by using a Task object to run the doFirstLongRunningOperation method and define continuations for the same Task that run the doSecondLongRunningOperation and doThirdLongRunningOperation methods in turn, like this:

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.Start();
    message.Text = "Processing Completed"; // When does this message appear?
}
```

```
private void doFirstLongRunningOperation()
{
    ...
}
private void doSecondLongRunningOperation(Task t)
{
    ...
}
private void doThirdLongRunningOperation(Task t)
{
    ...
}
```

Although this refactoring seems fairly simple, you should note a few points. Specifically, the signatures of the doSecondLongRunningOperation and doThirdLongRunningOperation methods have changed to accommodate the requirements of continuations. (The Task object that instigated the continuation is passed as a parameter to a continuation method.) More importantly, you need to ask yourself, “When is the message displayed in the TextBox control?” The issue with this second point is that although the Start method initiates a Task operation, it does not wait for it to complete, so the message appears while the processing is being performed rather than when it has finished.

This is a somewhat trivial example, but the general principle is important, and there are at least two solutions. The first is to wait for the Task operation to complete before displaying the message, like this:

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.Start();
    task.Wait();
    message.Text = "Processing Completed";
}
```

However, the call to the Wait method now blocks the thread executing the slowMethod method and obviates the purpose of using a Task operation in the first place.

> Important Generally speaking, you should never call the Wait method directly in the user interface thread.

A better solution is to define a continuation that displays the message and arrange for it to run only when the doThirdLongRunningOperation method finishes, in which case you can remove the call to the Wait method. You might be tempted to implement this continuation as a delegate as shown in bold in the following code (remember that a continuation is passed a Task object as an argument; that is the purpose of the t parameter to the delegate):

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.ContinueWith(t => message.Text = "Processing Complete");
    task.Start();
}
```

Unfortunately, this approach exposes another problem. If you try to run this code in debug mode, you'll find that the final continuation generates a System.Exception exception with the rather obscure message: The application called an interface that was marshalled for a different thread. The issue here is that only the user interface thread can manipulate user interface controls, and now you're attempting to write to a TextBox control from a different thread—the thread being used to run the Task operation.

You can resolve this problem by using the Dispatcher object. The Dispatcher object is a component of the user interface infrastructure, and you can send it requests to perform work on the user interface thread by calling its RunAsync method. This method takes an Action delegate that specifies the code to run. The details of the Dispatcher object and the RunAsync method are beyond the scope of this book, but the following example shows how you might use them to display the message required by the slowMethod method from a continuation:

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.ContinueWith(t => this.Dispatcher.RunAsync(
        CoreDispatcherPriority.Normal,
        () => message.Text = "Processing Complete"));
    task.Start();
}
```

This works, but it's messy and difficult to maintain. You now have a delegate (the continuation) specifying another delegate (the code to be run by RunAsync).

![](img/9e8943a8ec32fe260d556824a524bdf0_628_0.png)

## Defining asynchronous methods: the solution

The purpose of the async and await keywords in C# is to enable you to define and call methods that can run asynchronously. This means that you don't have to concern yourself with specifying continuations or scheduling code to run on Dispatcher objects to ensure that data is manipulated on the correct thread. Very simply:

- The async modifier indicates that a method contains functionality that can be run asynchronously.

- The await operator specifies the points at which this asynchronous functionality should be performed.
