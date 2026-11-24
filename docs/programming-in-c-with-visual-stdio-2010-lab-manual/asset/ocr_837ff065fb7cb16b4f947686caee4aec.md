IEventEnabledMeasuringDevice interface instead of the IMeasuringDevice interface:

+   • At the top of the code file, in the class definition, replace IMeasuringDevice with IEventEnabledMeasuringDevice.

Your code should resemble the following code example.

```
...
public abstract class MeasureDataDevice :
IEventEnabledMeasuringDevice, IDisposable
{ ...
```

+   4. In the task list, locate the TODO - Add the NewMeasurementTaken event task, and then double-click this task. This task is located at the end of the MeasureDataDevice class.

+   5. Remove the TODO - Add the NewMeasurementTaken event comment, and then declare an event named NewMeasurementTaken by using the same signature as the interface.

Your code should resemble the following code example.

```
/// <summary>
/// class implementation of the NewMeasurementTaken event.
/// </summary>
public event EventHandler NewMeasurementTaken;
...
// TODO - Add an OnMeasurementTaken method.
...
```

+   6. Below the event, remove the TODO - Add an OnMeasurementTaken method comment, and then add a protected virtual method named OnNewMeasurementTaken. The method should accept no parameters and have a void return type. The MeasureDataDevice class will use this method to raise the NewMeasurementTaken event.

Your code should resemble the following code example.

```
...
// Method to raise the NewMeasurementTaken event.
protected virtual void OnNewMeasurementTaken()
{
... }
...
```

+   7. In the OnNewMeasurementTaken method, add code to check that there is a subscriber for the NewMeasurementTaken event; if so, raise the event. The