Your code should resemble the following code example.

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }

    // New code to write to the log.
    if (loggingFileWriter != null)
    {
        loggingFileWriter.Writeline("Collecting Stopped.");
    }
}
```

+   12. In the task list, locate the comment TODO: Add code to log each time a measurement is taken. Double-click this comment to go to the relevant line in the MeasureDataDevice.cs file.

+   13. Remove the TODO comment and add code to write a message to the log file. Your code should check that the loggingFileWriter object is instantiated before writing the message.

Your code should resemble the following code example.

```
while (controller != null)
{
    System.Threading.Thread.Sleep(timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
    controller.TakeMeasurement() : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];
    if (loggingFileWriter != null)
    {
        loggingFileWriter.Writeline
        ("Measurement Taken: {0}", mostRecentMeasure.ToString());
    }
    x++;
    if (x == 10)
    {
        x = 0;
    }
}
```

+   14. Build the solution and correct any errors:

+   On the Build menu, click Build Solution. Correct any errors.