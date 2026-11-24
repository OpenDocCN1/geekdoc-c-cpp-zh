```
while (readStream.Position < readStream.Length)
{
    TestResult data =
    (TestResult)formatter.Deserialize(readStream);
    stressData.Insert(data);
}
}
```

# Task 4: Read the test data by using a BackgroundWorker object

+   1. In the Window_Loaded method, add code to perform the following tasks:
+      a. Create a BackgroundWorker object named workerThread.
+      b. Configure the workerThread object; the object should not report progress or support cancellation.

+   2. In the Window_Loaded method, add an event handler for the workerThread.DoWork event. When the event is raised, the event handler should invoke the ReadTestData method.

+   3. Add an event handler for the workerThread.RunWorkerComplete event. When the event is raised, the event handler should perform the following tasks:
+      a. Enable the displayResults button.
+      b. Display the message 'Ready' in the statusMessage StatusBarItem in the status bar at the bottom of the WPF window.

Hint: Set the Content property of a status bar item to display a message in that item.

+   4. At the end of the Window_Loaded method, add code to perform the following tasks:
+      a. Start the workerThread BackgroundWorker object running asynchronously.
+      b. Display the message "Reading Test Data..." in the statusMessage item in the status bar at the bottom of the WPF window.