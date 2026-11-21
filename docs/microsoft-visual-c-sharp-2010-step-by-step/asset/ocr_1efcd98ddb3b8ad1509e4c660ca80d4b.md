This code creates a new Thread object called workerThread. The constructor for the Thread class expects a delegate that references a method to run when the thread executes. This example uses a lambda expression to create an anonymous delegate that invokes the saveData method.

The Start method of the Thread class starts the thread running. The thread executes asynchronously—the Start method does not wait for the method run by the thread to complete.

+   6. On the Debug menu, click Start Debugging.

> Important Do not run the application without debugging.

+   7. When the WPF form appears, on the File menu, click New Member, provide some data for the new member, and then click Save Member Details. In the Bell Ringers dialog box, select the Members.txt file and then click Save (and overwrite the file if you are prompted).

The application stops in the saveData method and reports the exception “InvalidOperationException was unhandled” shown in the following image.

![](bbox=[0.22, 0.47, 0.9, 0.87])