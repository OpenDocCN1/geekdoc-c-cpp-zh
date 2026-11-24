to populate the **dataCaptured** array. This array acts as a fixed-length circular buffer, overwriting the oldest value each time a new measurement is taken. In a later module, you will modify this class to respond to events that the device raises whenever it detects a new measurement.

+   11. Locate the **StopCollecting** method, and then remove the default method body that Visual Studio inserts, which throws a **NotImplementedException** exception. Add a conditional code block that only runs if the **controller** object is not null. Your code should resemble the following code example.

```
```csharp
public void StopCollecting()
{
    if(controller != null)
    {
    }
}
```
```

+   12. In the conditional code block, add code to call the **StopDevice** method of the **controller** object, and then set the **controller** field to null. Your code should resemble the following code example.

```
```csharp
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

+   13. Locate the **GetRawData** method, and then remove the default method body that Visual Studio inserts, which throws a **NotImplementedException** exception. Add code to return the **dataCaptured** array. Your code should resemble the following code example.

```
```csharp
public int[] GetRawData()
{
    return dataCaptured;
}
```
```

+   14. Locate the **MetricValue** method, and then remove the default method body that Visual Studio inserts, which throws a **NotImplementedException** exception. Add code to check the current units and, if they are metric, return