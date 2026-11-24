+   3. Remove the TODO - Modify the class definition to implement the extended interface comment, and then modify the class definition to implement the IEventEnabledMeasuringDevice interface instead of the IMeasuringDevice interface.

+   4. In the task list, locate the TODO - Add the NewMeasurementTaken event task, and then double-click this task. This task is located at the end of the MeasureDataDevice class.

+   5. Remove the TODO - Add the NewMeasurementTaken event comment, and then declare an event named NewMeasurementTaken by using the same signature as the interface.

+   6. Below the event, remove the TODO - Add an OnMeasurementTaken method comment, and then add a protected virtual method named OnNewMeasurementTaken. The method should accept no parameters and have a void return type. The MeasureDataDevice class will use this method to raise the NewMeasurementTaken event.

+   7. In the OnNewMeasurementTaken method, add code to check that there is a subscriber for the NewMeasurementTaken event, if so, raise the event. The signature of the EventHandler delegate defines two parameters: an object parameter that indicates the object that raised the event and an EventArgs parameter that provides any additional data that is passed to the event handler. Set the object parameter to this and the EventArgs parameter to null.

> Note: It is good programming practice to check that there are subscribers for an event before you raise it. If an event has no subscribers, the related delegate is null, and the .NET Framework runtime will throw an exception if the event is raised.

# Task 4: Add a BackgroundWorker member to the MeasureDataDevice class

+   1. In the task list, locate the TODO - Declare a BackgroundWorker to generate data task, and then double-click this task. This task is located near the top of the MeasureDataDevice class.

+   2. Remove the TODO - Declare a BackgroundWorker to generate data comment, and then add a private BackgroundWorker member named dataCollector to the class.