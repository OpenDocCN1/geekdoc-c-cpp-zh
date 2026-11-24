
## Using Events

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_129_0.png)

### Key Points

After you have defined an event, you can use the event in your application. You can subscribe to the event in consuming types and applications and raise the event in your type.

### Subscribing to an Event

To subscribe to an event, you use the += compound assignment operator in the same way that you add a method reference to a delegate.

The following code example shows how to add a subscriber to the MyEvent event.

```
MyEvent += new MyEventDelegate(myHandlingMethod);
```

In addition to subscribing to an event, you can unsubscribe from an event. To unsubscribe from an event, you use the -= compound assignment operator.

The following code example shows how to remove a subscriber from the MyEvent event.

```
MyEvent -= myHandlingMethod;
```

### Raising an Event

To raise an event, you use the event name and specify the parameters in parentheses, similar to calling a method. When you raise an event, you should first check that the event is not null. If there are no subscribers, you should not attempt to raise the event. If you attempt to raise an event that has no subscribers, the code will throw a NullReferenceException exception.

The following code example shows how to raise an event.

```
if (MyEvent != null)
{
    EventArgs args = new EventArgs();
    MyEvent(this, args);
}
```

Note: Best practices state that you should use an On method when you raise an event. For more information about On methods, see "Best Practices for Using Events" later in this module.

Question: Can consuming classes raise an event?

### Additional Reading

For more information about how to publish events, see the How to: Publish Events that Conform to .NET Framework Guidelines (C# Programming Guide) page at http://go.microsoft.com/fwlink/?LinkId=192959.

For more information about how to hook up events, see the How to: Hook Up Events By Using IntelliSense (C#) page at http://go.microsoft.com/fwlink/?LinkId=192962.

## Best Practices for Using Events

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_131_0.png)

### Key Points

When you develop a type that uses events, you should adhere to best practices as closely as possible. Adhering to best practices will help to ensure that other developers will require minimal additional knowledge to create types that consume your type. The best practices also help to ensure that any changes that you make in the future will not cause breaking changes to any applications that already use your type.

### Best Practice: Use the Standard Event Signature

When you define the delegate for an event, you should use the standard event signature. An event should specify void as the return type and also specify two parameters: the first parameter should be an object called sender and the second parameter should be a type that derives from the EventArgs class called e. You should define your own class that inherits from the EventArgs class instead of using the EventArgs class, unless you are sure that you will never need to pass any information in the event arguments in the future—in which case, you can use the EventArgs class. When you develop a class to hold the event arguments for your type, it is normal to name the class MyNameEventArgs, where you replace MyName with either the name of the event or a name related to the type of the arguments that are passed. Naming the type based on the data it represents rather than the event for which it is being developed can lead to reusable types and is therefore often better.

### Best Practice: Use a Protected Virtual Method to Raise an Event

When you define an event in your type, define a protected virtual method that raises the event. The method should be named according to the name of the event, but prefixed with the word On; for example, the method to raise the MyEvent event would be named OnMyEvent. The On event should take the same parameters as the event and contain logic; for example, it should check that the event is not null before it raises the event. When you need to raise the event in your type, you can then use the On method instead of raising the method directly. This reduces code duplication because you no longer need to check that the event is not null every time you raise the event.

The On method should be protected and virtual. This enables any classes that derive from your type to modify the process when an event is raised; for example, by adding validation to a property in the event arguments and throwing an exception if the value is not valid. By using a protected virtual method to raise the exception if the argument does not pass validation checks you can modify the method in any child classes if the validation rules change. If you use an On method, the new validation will apply to occurrences where you raise the event in your type and any occurrences where the event is raised in the child class.

### Best Practice: Do Not Pass Null Values to an Event

When you raise an event, it can be tempting to use null as a parameter. You should avoid passing null and always pass instantiated objects as parameters. For the sender parameter, you should normally use the this keyword. You should not omit the sender parameter because consuming applications will often depend on this parameter.

Question: What is the naming convention for methods that encapsulate the logic associated with raising an event?

## Using Events in Graphical Applications

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_133_0.png)

### Key Points

Graphical applications use a large number of events. Graphical applications typically involve a lot of user interaction; when users click a button, they expect the application to respond immediately. When you develop a graphical application, you can use events to respond immediately to users when they interact with the interface. For example, a button exposes a Click event, and you can add event handlers by subscribing to the Click event; in the event handler, you add code to handle the click event and perform the appropriate logic.

### Threading in .NET Framework Applications

When you write a simple application, you use a single thread. All of your code runs sequentially on that thread. If a process takes a long time to complete, the application will pause while it waits for that process to finish. You will often need to develop applications that do not hang while long-running processes complete. In the .NET Framework, you solve this problem by using threads. You can use several threads in your applications. Each thread can run concurrently with other threads, which means that the application no longer needs to wait while a long-running process completes. The long-running process can be performed on a different thread, and the application can continue with other tasks.

### The User Interface and Threading

Graphical applications in the .NET Framework use threading like every other application. In the .NET Framework, all interaction with the user interface (UI) must be performed on a single thread, often referred to as the UI thread. The UI thread is the only thread that can update the UI or respond to events that the UI raises. You can use other threads with the UI thread to ensure that your graphical application remains responsive; however, you must marshal data between the threads to ensure thread safety. You can manually implement this logic, or you can use the BackgroundWorker thread.

### Using the BackgroundWorker Class to Implement Multithreading

The BackgroundWorker class enables you to run code on another thread. The BackgroundWorker class includes events that indicate the progress of the thread. A UI can subscribe to these events and update the screen by using the UI thread. This enables you to build a UI that remains responsive and up to date.

Note: Although the BackgroundWorker class works well with UIs, you are not restricted to using it in this environment. You can employ a BackgroundWorker object whenever you need to run code on a separate thread and report the progress of that code.

To use the BackgroundWorker class, perform the following steps:

- 1. Create an instance of the BackgroundWorker class.
- 2. Add a handler for the DoWork event. The event handler for the DoWork event should contain the code that you need to perform on a separate thread. Optionally, you can use the ReportProgress method of the BackgroundWorker object to report the status of the operation.
- 3. Optionally, add a handler for the ProgressChanged event. The ProgressChanged event handler runs on the UI thread so you can add code to update the UI. The ProgressChanged event is raised whenever you call the ReportProgress method.
- 4. Optionally, add a handler for the RunWorkerCompleted event. This event is raised when the method you associated with the DoWork event completes. The handler for the RunWorkerCompleted event runs on the UI thread, so it can update the UI.
