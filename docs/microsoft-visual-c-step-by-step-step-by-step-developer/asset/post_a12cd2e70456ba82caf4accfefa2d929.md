
one or more threads in an application might be waiting for long-running memory access, I/O, or network operation to complete, leaving the corresponding processors free. In this case, the optimal number of threads might be more than the number of available processors. WinRT follows an iterative strategy, known as a _hill-climbing algorithm_, to dynamically determine the ideal number of threads for the current workload.

The important point is that all you have to do in your code is divide, or _partition_, your application into tasks that can be run in parallel. WinRT takes responsibility for creating the appropriate number of threads based on your computer’s processor architecture and workload, associating your tasks with these threads and arranging for them to be run efficiently.

![](img/9e8943a8ec32fe260d556824a524bdf0_588_0.png)

> **Note** It doesn’t matter if you partition your work into too many tasks because WinRT will attempt to run only as many concurrent threads as is practical. In fact, you’re encouraged to _overpartition_ your work because this will help ensure that your application scales if you move it to a computer that has more processors available.

## Creating, running, and controlling tasks

You can create Task objects by using the Task constructor. This constructor is overloaded, but all versions expect you to provide an Action delegate as a parameter. Chapter 20, “Decoupling application logic and handling events,” illustrated that an Action delegate references a method that does not return a value. A Task object invokes this delegate when it is scheduled to run. The following example creates a Task object that uses a delegate to run the method called doWork:

```
Task task = new Task(doWork);
...
private void doWork()
{
    // The task runs this code when it is started
    ...
}
```

![](img/9e8943a8ec32fe260d556824a524bdf0_588_1.png)

> **Tip** The default Action type references a method that takes no parameters. Other overloads of the Task constructor take an Action<object> parameter representing a delegate that refers to a method that takes a single object parameter. With these overloads, you can pass data into the method run by the task. The following code shows an example:

```
Action<object> action;
action = doWorkWithObject;
object parameterData = ...;
Task task = new Task(action, parameterData);
...
private void doWorkWithObject(object o)
{
    ...
}
```

After you create a Task object, you can run it by using the Start method, like this:

```
Task task = new Task(...);
task.Start();
```

The Start method is overloaded, and you can optionally specify a TaskCreationOptions object to provide hints about how to schedule and run the task.

> **More Info**. For more information about the TaskCreationOptions enumeration, consult the documentation describing the .NET class library that is provided with Visual Studio.

Creating and running a task is a very common process, and the Task class provides the static Run method with which you can combine these operations. The Run method takes an Action delegate specifying the operation to perform (like the Task constructor) but runs the task immediately. It returns a reference to the Task object. You can use it like this:

```
Task task = Task.Run(() => doWork());
```

When the method run by the task completes, the task finishes, and the thread used to run the task can be recycled to execute another task.

When a task completes, you can arrange for another task to be scheduled immediately by creating a continuation. To do this, you call the ContinueWith method of a Task object. When the action performed by the Task object completes, the scheduler automatically creates a new Task object to run the action specified by the ContinueWith method. The method specified by the continuation expects a Task parameter, and the scheduler passes into the method a reference to the task that completed. The value returned by ContinueWith is a reference to the new Task object. The following code example creates a Task object that runs the doWork method and specifies a continuation that runs the doMoreWork method in a new task when the first task completes:

```
Task task = new Task(doWork);
task.Start();
Task newTask = task.ContinueWith(doMoreWork);
...
private void doWork()
{
    // The task runs this code when it is started
    ...
}
private void doMoreWork(Task task)
{
    // The continuation runs this code when doWork completes
    ...
}
```

The ContinueWith method is heavily overloaded, and you can provide parameters that specify additional items, including a TaskContinuationOptions value. The TaskContinuationOptions type is an enumeration that contains a superset of the values in the TaskCreationOptions enumeration. The additional values available include the following:

- **NotOnCanceled and OnlyOnCanceled** The NotOnCanceled option specifies that the continuation should run only if the previous action completes and is not canceled. The OnlyOnCanceled option specifies that the continuation should run only if the previous action is canceled. The section “Canceling tasks and handling exceptions” later in this chapter describes how to cancel a task.

- **NotOnFaulted and OnlyOnFaulted** The NotOnFaulted option indicates that the continuation should run only if the previous action completes and does not throw an unhandled exception. The OnlyOnFaulted option causes the continuation to run only if the previous action throws an unhandled exception. The section “Canceling tasks and handling exceptions” provides more information on how to manage cancellation in a task.

- **NotOnRanToCompletion and OnlyOnRanToCompletion** The NotOnRanToCompletion option specifies that the continuation should run only if the previous action does not complete successfully; it must either be canceled or throw an exception. OnlyOnRanToCompletion causes the continuation to run only if the previous action completes successfully.

The following code example shows how to add a continuation to a task that runs only if the initial action does not throw an unhandled exception:

```
Task task2 = ...
task2.Start();
...
task2.Wait(); // Wait at this point until task2 completes
```

A common requirement of applications that invoke operations in parallel is to synchronize tasks. The Task class provides the Wait method, which implements a simple task-coordination mechanism. Using this method, you can suspend execution of the current thread until the specified task completes, like this:

```
Task task2 = ... task2.Start(); ... task2.Wait(); // Wait at this point until task2 completes
```

You can wait for a set of tasks by using the static WaitAll and WaitAny methods of the Task class. Both methods take a params array containing a set of Task objects. The WaitAll method waits until all specified tasks have completed, and WaitAny stops until at least one of the specified tasks has finished. You use them like this:

```
Task.WaitAll(task1, task2); // Wait for both task and task2 to complete
Task.WaitAny(task1, task2); // Wait for either task or task2 to complete
```

## Using the Task class to implement parallelism

In the next exercise, you'll use the Task class to parallelize processor-intensive code in an application, and you'll see how this parallelization reduces the time taken for the application to run by spreading the computations across multiple processor cores. The application, called GraphDemo, consists of a page that uses an Image control to display a graph. The application plots the points for the graph by performing a complex calculation.

> Note. The exercises in this chapter are intended to be run on a computer with a multicore processor. If you have a single-core CPU, you won't observe the same effects. Additionally, you will run the app in debug mode. This mode is not optimized for maximum performance, but it provides access to performance information that's not available in release mode. As long as you run all the tests performed using this app in the same mode, the results will provide a valid performance comparison. You shouldn't start any additional programs or services between exercises because these might affect the results that you see.

## To examine and run the GraphDemo single-threaded application

- 1. Start Microsoft Visual Studio 2022, if it is not already running.

- 2. Open the GraphDemo solution, which is located in the \\Microsoft Press\\VCBS\\Chapter 23\\ GraphDemo folder in your Documents folder. This is a UWP app.

- 3. In Solution Explorer, in the GraphDemo project, double-click the MainPage.xaml to display the form in the Design view window.

Apart from the Grid control defining the layout, the form contains the following important controls:

- **An Image control called graphImage** This image control displays the graph rendered by the application.

- **A Button control called plotButton** The user selects this button to generate the data for the graph and display it in the graphImage control.

> Note. In the interest of keeping the operation of the application in this exercise simple, it displays the button on the page. In a production UWP app, buttons such as this should be located on a command bar.

- **A TextBlock control called duration** The application displays the time taken to generate and render the data for the graph in this label.
