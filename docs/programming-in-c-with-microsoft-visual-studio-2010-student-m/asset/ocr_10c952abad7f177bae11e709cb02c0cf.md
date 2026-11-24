# Task 6: Modify the MeasureLengthDevice and MeasureMassDevice classes to inherit from the MeasureDataDevice abstract class

In this task, you will remove the duplicated code from the MeasureLengthDevice and MeasureMassDevice classes by modifying them to inherit from the MeasureDataDevice abstract class that you created in the previous task.

+   1. In the MeasureLengthDevice.cs file, modify the declaration of the MeasureLengthDevice class so that, in addition to implementing the IMeasuringDevice interface, it also inherits from the MeasureDataDevice class:

+   • In the MeasureLengthDevice.cs file, change the class declaration as shown in the following code example.

```
public class MeasureLengthDevice : MeasureDataDevice, IMeasuringDevice
```

+   2. Remove the StartCollecting method from the MeasureLengthDevice class:

+   • Remove the code in the following code example.

```
/// <summary>
/// Starts the measuring device.
/// </summary>
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

+   3. Remove the StopCollecting method from the MeasureLengthDevice class:

+   • Remove the code in the following code example.

```
/// <summary>
/// Stops the measuring device.
/// </summary>
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

+   4. Remove the GetRawData method from the MeasureLengthDevice class: