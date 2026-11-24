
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

Note: You cannot use IntelliSense to automatically generate the stub for the device_NewMeasurementTaken method, as you did in earlier tasks.

- 4. In the startCollecting_Click method, remove the TODO - Hook up the event handler to the event comment, and add code to connect the newMeasurementTaken delegate to the NewMeasurementTaken event of the device object. The device object is an instance of the MeasureMassDevice class, which inherits from the MeasureDataDevice abstract class.

Hint: To connect a delegate to an event, use the += compound assignment operator on the event.

## Task 12: Implement the device_NewMeasurementTaken event-handling method

- 1. In the task list, locate the TODO - Add the device_NewMeasurementTaken event handler method to update the UI with the new measurement task, and then double-click this task.
- 2. Remove the TODO - Add the device_NewMeasurementTaken event handler method to update the UI with the new measurement comment, and add a private event-handler method named device_NewMeasurementTaken. The method should not return a value, but should take the following parameters:
    - a. An object named sender.
    - b. An EventArgs object named e.
- 3. In the device_NewMeasurementTaken method, add code to check that the device member is not null. If the device member is not null, perform the following tasks:
    - a. Update the Text property of the mostRecentMeasureBox text box with the value of the device.MostRecentMeasure property.

    **Hint:** Use the ToString method to convert the value that the device.MostRecentMeasure property returns from an integer to a string.

    - b. Update the Text property of the metricValueBox text box with the value that the device.MetricValue method returns.
    - c. Update the Text property of the imperialValueBox text box with the value that the device.ImperialValue method returns.
    - d. Reset the rawDataValues.ItemsSource property to null.
    - e. Set the rawDataValues.ItemsSource property to the value that the device.GetRawData method returns.

    **Note:** The final two steps are both necessary to ensure that the data-binding mechanism that the Raw Data box uses on the WPF window updates the display correctly.

## Task 13: Disconnect the event handler

- 1. In the task list, locate the TODO - Disconnect the event handler task, and then double-click this task. This task is located in the stopCollecting_Click method, which runs when the user clicks the Stop Collecting button.
- 2. Remove the TODO - Disconnect the event handler comment, and add code to disconnect the newMeasurementTaken delegate from the device.NewMeasurementTaken event.

**Hint:** To disconnect a delegate from an event, use the -= compound assignment operator on the event.

## Task 14: Test the solution

- 1. Build the project and correct any errors.
- 2. Start the application.
- 3. Click Start Collecting, and verify that measurement values begin to appear in the Raw Data box.

The MeasureMassDevice object used by the application takes metric measurements and stores them, before raising the NewMeasurementTaken event. The event calls code that updates the UI with the latest information. Continue to watch the Raw Data list box to see the buffer fill with data and then begin to overwrite earlier values.

- 4. Click Stop Collecting, and verify that the UI no longer updates.
- 5. Click Start Collecting again. Verify that the Raw Data list box is cleared and that new measurement data is captured and displayed.
- 6. Click Stop Collecting
- 7. Close the application, and then return to Visual Studio.

## Exercise 2: Using Lambda Expressions to Specify Code

In this exercise, you will declare a new delegate type and a new EventArgs type to support the HeartBeat event. You will modify the IMeasuringDevice interface and the MeasureDataDevice class to generate the heartbeat using a BackgroundWorker object. You will specify the code to run on the new thread by using a lambda expression.

In the ReportProgress event handler, you will specify the code to notify the client application with another lambda expression.

You will handle the HeartBeat event in the WPF application by using a lambda expression.

The main tasks for this exercise are as follows:

- 1. Open the Events solution.
- 2. Define a new EventArgs class to support heartbeat events.
- 3. Declare a new delegate type.
- 4. Update the IEventEnabledMeasuringDevice interface.
- 5. Add the HeartBeat event and HeartBeatInterval property to the MeasureDataDevice class.
- 6. Use a BackgroundWorker object to generate the heartbeat.
- 7. Call the StartHeartBeat method when the MeasureDataDevice object starts running.
- 8. Dispose of the heartBeatTimer BackgroundWorker object when the MeasureDataDevice object is destroyed.
- 9. Update the constructor for the MeasureMassDevice class.
- 10. Handle the HeartBeat event in the UI.
- 11. Test the solution.

### Task 1: Open the Events solution

- Open the Events solution in the E:\Labfiles\Lab 11\Ex2\Starter folder.

> Note: The Events solution in the Ex2 folder is functionally the same as the code that you completed in Exercise 1; however, it includes an updated task list to enable you to complete this exercise.

### Task 2: Define a new EventArgs class to support heartbeat events

- 1. In the MeasuringDevice project, add a new code file named HeartBeatEvent.cs.
- 2. In the code file, add a using directive to bring the System namespace into scope.
- 3. Define a new class named HeartBeatEventArgs in the MeasuringDevice namespace. The class should extend the EventArgs class.

> Note: A custom event arguments class can contain any number of properties; these properties store information when the event is raised, enabling an event handler to receive event-specific information when the event is handled.

- 4. In the HeartBeatEventArgs class, add a read-only automatic DateTime property named TimeStamp.
