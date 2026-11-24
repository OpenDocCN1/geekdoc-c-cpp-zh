+   - To use the Mod8GetMeasurementsMethod snippet, add a blank line immediately after the closing brace of the StartCollecting method, type Mod8GetMeasurementsMethod and then press the TAB key.

This is the same method that you defined for the MeasureLengthDevice class.

+   12. Locate the StopCollecting method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add a conditional code block that only runs if the controller object is not null.

Your code should resemble the following code example.

```
```
public void StopCollecting()
{
    if(controller != null)
    {
    }
}
```
```

+   13. In the conditional code block, add code to call the StopDevice method of the controller object, and then set the controller field to null.

Your code should resemble the following code example.

```
```
public void StopCollecting()
{
    if(controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```
```

+   14. Locate the GetRawData method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add code to return the dataCaptured array.

Your code should resemble the following code example.

```
```
public int[] GetRawData()
{
    return dataCaptured;
}
```
```

+   15. Locate the MetricValue method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException