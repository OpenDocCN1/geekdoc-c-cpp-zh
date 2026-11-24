13. Disconnect the event handler.

14. Test the solution.

# Task 1: Open the Events solution

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

+   2. Open Visual Studio 2010.

+   3. Open the Events solution in the E:\Labfiles\Lab 11\Ex1\Starter folder.

# Task 2: Create a new interface that extends the IMeasuringDevice interface

+   1. In the MeasuringDevice project, add a new interface named IEventEnabledMeasuringDevice in a file named IEventEnabledMeasuringDevice.cs.

> Note: Creating a new interface that extends an existing interface is good programming practice, because it preserves the structure of the original interface for backward compatibility with preexisting code. All preexisting code can reference the original interface, and new code can reference the new interface and take advantage of any new functionality.

+   2. Modify the interface definition so that the IEventEnabledMeasuringDevice interface extends the IMeasuringDevice interface.

+   3. In the IEventEnabledMeasuringDevice interface, add an event named NewMeasurementTaken by using the base EventHandler delegate.

+   4. Build the application to enable Microsoft IntelliSense® to reflect your changes.

# Task 3: Add the NewMeasurementTaken event to the MeasureDataDevice class

+   1. Review the task list.

+   2. Locate the TODO - Modify the class definition to implement the extended interface task, and then double-click this task. This task is located in the MeasureDataDevice class file.