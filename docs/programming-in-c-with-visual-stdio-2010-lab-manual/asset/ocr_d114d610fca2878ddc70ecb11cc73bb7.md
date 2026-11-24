```
... dataCollector.ReportProgress(0);

i++;
if (i > 9)
{
    i = 0;
}
...
```

# Task 7: Implement the dataCollector_ProgressChanged method

+   1. Locate the dataCollector_ProgressChanged method.
+   
+   This method was generated during an earlier task. It runs when the ProgressChanged event is raised. In this exercise, this event occurs when the dataCollector_DoWork method takes and stores a new measurement.

+   2. In the event handler, delete the exception code and then invoke the OnNewMeasurementTaken method, passing no parameters.
+   
+   The OnNewMeasurementTaken method raises the NewMeasurementTaken event that you defined earlier. You will modify the UI to subscribe to this event so that when it is raised, the UI can update the displayed information.
+   
+   Your code should resemble the following code example.

```
... void dataCollector_ProgressChanged(object sender,
    ProgressChangedEventArgs e)
{
    OnNewMeasurementTaken();
}
...
```

# Task 8: Call the GetMeasurements method to start collecting measurements

+   1. In the task list, locate the TODO - Call the GetMeasurements method task, and then double-click this task. This task is located in the StartCollecting method.