# Task 2: Add properties to the IMeasuringDeviceWithProperties interface

1. Review the task list:

+   a. If the task list is not already visible, on the View menu, click Task List.

+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

2. Open the IMeasuringDeviceWithProperties.cs file:

+   In Solution Explorer, double-click IMeasuringDeviceWithProperties.cs.

3. Remove the comment TODO: Add properties to the interface.:

+   Delete the following line of code.

```
// TODO: Add properties to the interface.
```

4. Add a read-only property to the interface of type Units called UnitsToUse. Your code should resemble the following code example.

```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
}
```

5. Add a read-only property to the interface of type int[] called DataCaptured. Your code should resemble the following code example.

```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
    int[] DataCaptured { get; }
}
```

6. Add a read-only property to the interface of type int called MostRecentMeasure. Your code should resemble the following code example.