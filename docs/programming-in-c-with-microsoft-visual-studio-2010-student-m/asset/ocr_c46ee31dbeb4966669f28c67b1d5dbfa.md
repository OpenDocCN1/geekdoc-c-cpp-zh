b. In the Open Project dialog box, in the File name box, move to the E:\LabFiles\Lab 8\Ex3\Starter folder, click Module8.sln, and then click Open.

# Task 2: Create the MeasureMassDevice class

+   1. Review the task list:

+   a. If the task list is not already visible, on the View menu, click Task List.

+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

+   2. Open the MeasureMassDevice.cs file:

+   In Solution Explorer, double-click MeasureMassDevice.cs.

+   3. Replace the TODO comment with a public class named MeasureMassDevice. Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    public class MeasureMassDevice
    {
    }
}
```

+   4. Modify the MeasureMassDevice class declaration to implement the IMeasuringDevice interface. Your code should resemble the following code example.

```
public class MeasureMassDevice : IMeasuringDevice
{
}
```

+   5. Use the Implement Interface Wizard to generate method stubs for each of the methods in the IMeasuringDevice interface:

+   Right-click IMeasuringDevice, point to Implement Interface, and then click Implement Interface.

+   6. Bring the DeviceControl namespace into scope:

+   At the start of the file, after the existing using statements, add the statement in the following code example.