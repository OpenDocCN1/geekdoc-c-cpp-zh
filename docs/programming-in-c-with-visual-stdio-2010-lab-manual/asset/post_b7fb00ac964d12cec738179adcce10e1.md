
## Task 5: Add the GetMeasurements method to the MeasureDataDevice class

The GetMeasurements method will initialize the dataCollector BackgroundWorker member to poll for new measurements and raise the NewMeasurementTaken event each time it detects a new measurement.

- 1. In the task list, locate the TODO - Implement the GetMeasurements method task, and then double-click this task.
- 2. Remove the TODO - Implement the GetMeasurements method comment, and then add a new public method named GetMeasurements to the class. This method should take no parameters and not return a value.
- 3. In the GetMeasurements method, add code to perform the following actions:
  - a. Instantiate the dataCollector BackgroundWorker member.
  - b. Specify that the dataCollector BackgroundWorker member supports cancellation.
  - c. Specify that the dataCollector BackgroundWorker member reports progress while running.

Hint: Set the WorkerSupportsCancellation and WorkerReportsProgress properties.

- 4. Add the following code to instantiate a DoWorkEventHandler delegate that refers to a method called dataCollector_DoWork. Attach the delegate to the DoWork event property of the dataCollector member. The dataCollector object will call the dataCollector_DoWork method when the DoWork event is raised.

Hint: Use IntelliSense to generate a code stub for the dataCollector_DoWork method. To do this, type the first part of the line of code, up to the += operators, and then press the TAB key twice. Visual Studio uses a built-in code snippet to complete the line of code and then add a method stub. You can do this each time you hook up an event handler to an event by using the += compound assignment operator.

```
...
dataCollector.WorkerReportsProgress = true;
dataCollector_DoWork +=
new DoWorkEventHandler(dataCollector_DoWork);
} ...
```

- 5. Using the same technique as in the previous step, instantiate a **ProgressChangedEventHandler** delegate that refers to a method called **dataCollector_ProgressChanged**. Attach this delegate to the **ProgressChanged** event property of the **dataCollector** member. The **dataCollector** object will call the **dataCollector_ProgressChanged** method when the **ProgressChanged** event is raised.

- 6. Add code to start the **dataCollector BackgroundWorker** object running asynchronously.

## Task 6: Implement the dataCollector_DoWork method

- 1. Underneath the **GetMeasurements** method, locate the **dataCollector_DoWork** method.

This method was generated during the previous task. It runs on a background thread, and its purpose is to collect and store measurement data.

- 2. In the **dataCollector_DoWork** method, remove the statement that raises the **NotImplementedException** exception and add code to perform the following actions:
  - a. Instantiate the **dataCaptured** array with a new integer array that contains 10 items.
  - b. Define an integer **i** with an initial value of zero. You will use this variable to track the current position in the **dataCaptured** array.
  - c. Add a **while** loop that runs until the **dataCollector.CancellationPending** property is **false**.
- 3. In the **while** loop, add code to perform the following actions:
  - a. Invoke the **controller.TakeMeasurement** method, and store the result in the **dataCaptured** array at the position that the integer **i** indicates. The **TakeMeasurement** method of the **controller** object blocks until a new measurement is available.
  - b. Update the **mostRecentCapture** property to contain the value in the **dataCaptured** array at the position that the integer **i** indicates.
  - c. If the value of the **disposed** variable is **true**, terminate the **while** loop. This step ensures that the measurement collection stops when the **MeasureDataDevice** object is destroyed.
- 4. Add code to the **while** loop after the statements that you added in the previous step to perform the following actions:
  - a. Check whether the loggingFileWriter property is null.
  - b. If the loggingFileWriter property is not null, call the loggingFileWriter.WriteLine method, passing a string parameter of the format “Measurement - mostRecentMeasure” where mostRecentMeasure is the value of the mostRecentMeasure variable.

> **Note:** The loggingFileWriter property is a simple StreamWriter object that writes to a text file. This property is initialized in the StartCollecting method. You can use the WriteLine method to write to a StreamWriter object.

- 5. Add a line of code to the end of the while loop to invoke the dataCollector.ReportProgress method, passing zero as the parameter.

The ReportProgress method raises the ReportProgress event and is normally used to return the percentage completion of the tasks assigned to the BackgroundWorker object. You can use the ReportProgress event to update progress bars or time estimates in the UI. In this case, because the task will run indefinitely until canceled, you will use the ReportProgress event as a mechanism to prompt the UI to refresh the display with the new measurement.

- 6. Add code to the end of the while loop to perform the following actions:
  - a. Increment the integer i.
  - b. If the value of the integer is greater than nine, reset i to zero.

You are using the integer i as a pointer to the next position to write to in the dataCaptured array. This array has space for 10 measurements. When element 9 is filled, the device will start to overwrite data beginning at element 0.

## Task 7: Implement the dataCollector_ProgressChanged method

- 1. Locate the dataCollector_ProgressChanged method.

This method was generated during an earlier task. It runs when the ProgressChanged event is raised. In this exercise, this event occurs when the dataCollector_DoWork method takes and stores a new measurement.

- 2. In the event handler, delete the exception code, and then invoke the OnNewMeasurementTaken method, passing no parameters.

The OnNewMeasurementTaken method raises the NewMeasurementTaken event that you defined earlier. You will modify the UI to subscribe to this event, so that when it is raised, the UI can update the displayed information.

## Task 8: Call the GetMeasurements method to start collecting measurements

- 1. In the task list, locate the TODO - Call the GetMeasurements method task, and then double-click this task. This task is located in the StartCollecting method.
- 2. Remove the TODO - Call the GetMeasurements method comment, and add a line of code to invoke the GetMeasurements method.

## Task 9: Call the CancelAsync method to stop collecting measurements

- 1. In the task list, locate the TODO - Cancel the data collector task, and then double-click this task. This task is located in the StopCollecting method.
- 2. Remove the TODO - Cancel the data collector comment and add code to perform the following actions:
  - a. Check that the dataCollector member is not null.
  - b. If the dataCollector member is not null, call the CancelAsync method to stop the work performed by the dataCollector BackgroundWorker object.

## Task 10: Dispose of the BackgroundWorker object when the MeasureDataDevice object is destroyed

- 1. In the task list, locate the TODO - Dispose of the data collector task, and then double-click this task. This task is located in the Dispose method of the MeasureDataDevice class.
- 2. Remove the TODO - Dispose of the data collector comment and add code to perform the following actions:
  - a. Check that the dataCollector member is not null.
  - b. If the dataCollector member is not null, call the Dispose method to dispose of the dataCollector instance.

## Task 11: Update the UI to handle measurement events

- 1. In the task list, locate the TODO - Declare a delegate to reference NewMeasurementEvent task, and then double-click this task. This task is located in the code behind the MainWindow.xaml window.
- 2. Remove the comment and add code to define a delegate of type EventHandler named newMeasurementTaken.
- 3. In the startCollecting_Click method, remove the comment TODO - use a delegate to refer to the event handler, and add code to initialize the newMeasurementTaken delegate with a new EventHandler delegate that is based on a method named device_NewMeasurementTaken. You will create the device_NewMeasurementTaken method in the next task.

> Note: You cannot use IntelliSense to automatically generate the stub for the device_NewMeasurementTaken method, as you did in earlier tasks.

- 4. In the startCollecting_Click method, remove the TODO - Hook up the event handler to the event comment, and add code to connect the newMeasurementTaken delegate to the NewMeasurementTaken event of the device object. The device object is an instance of the MeasureMassDevice class, which inherits from the MeasureDataDevice abstract class.

> Hint: To connect a delegate to an event, use the += compound assignment operator on the event.

## Task 12: Implement the device_NewMeasurementTaken event-handling method

- 1. In the task list, locate the TODO - Add the device_NewMeasurementTaken event handler method to update the UI with the new measurement task, and then double-click this task.
- 2. Remove the TODO - Add the device_NewMeasurementTaken event handler method to update the UI with the new measurement comment, and add a private event-handler method named device_NewMeasurementTaken. The method should not return a value, but should take the following parameters:
  - a. An object named sender.
