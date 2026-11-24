3. In the **startCollecting_Click** method, remove the comment TODO - use a delegate to refer to the event handler, and add code to initialize the **newMeasurementTaken** delegate with a new **EventHandler** delegate that is based on a method named **device_NewMeasurementTaken**. You will create the **device_NewMeasurementTaken** method in the next task.

**Note:** You cannot use IntelliSense to automatically generate the stub for the **device_NewMeasurementTaken** method, as you did in earlier tasks.

Your code should resemble the following code example.

```
...
// Hook up the delegate to an event handler method.
newMeasurementTaken = new EventHandler(device_NewMeasurementTaken);
// TODO - Hook up the event handler to the event.
...
```

4. In the **startCollecting_Click** method, remove the TODO - Hook up the event handler to the event comment, and add code to connect the **newMeasurementTaken** delegate to the **NewMeasurementTaken** event of the device object. The **device** object is an instance of the **MeasureMassDevice** class, which inherits from the **MeasureDataDevice** abstract class.

**Hint:** To connect a delegate to an event, use the `+=` compound assignment operator on the event.

Your code should resemble the following code example.

```
...
newMeasurementTaken = new EventHandler(device_NewMeasurementTaken);
device.NewMeasurementTaken += newMeasurementTaken;
LoggingFileNameBox.Text = device.GetLoggingFile();
...
```