# Task 3: Modify the MeasureDataDevice class to implement the ILoggingMeasuringDevice interface

In this task, you will modify the existing MeasureDataDevice class to implement the ILoggingMeasuringDevice interface. You will add code to enable logging and modify existing methods to use the logging functionality.

+   1. Open the MeasureDataDevice.cs file:
+      • In Solution Explorer, double-click MeasureDataDevice.cs.

+   2. Remove the comment TODO: Modify this class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface above the MeasureDataDevice class. Modify the MeasureDataDevice class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface.
+   Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    // TODO: Modify this class to implement the IDisposable interface.
    public abstract class MeasureDataDevice : ILoggingMeasuringDevice
    {
        ...
    }
}
```

+   3. In the task list, locate the comment TODO: Add fields necessary to support logging. Double-click this item to go to the relevant line in the MeasureDataDevice.cs file.

+   4. Remove the TODO comment and add a string field named loggingFileName. This field must be accessible to classes that inherit from this class. This field will store the file name and path for the log file.
+   Your code should resemble the following code example.

```
...
protected DeviceType measurementType;
```