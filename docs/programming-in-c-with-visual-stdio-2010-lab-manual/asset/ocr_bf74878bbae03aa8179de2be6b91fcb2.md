| Name | Type | Accessor |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

DeviceType is an enumeration that contains the values LENGTH and MASS. It is used to specify the type of measurement that the device records. It is defined in the DeviceController project.

Your code should resemble the following code example.

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private DeviceType measurementType;
```

+   7. Modify the measurementType field to make it constant and initialize it to DeviceType.LENGTH.

Your modified code should resemble the following code example.

```
private const DeviceType measurementType = DeviceType.LENGTH;
```

+   8. Locate the StartCollecting method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add code to the StartCollecting method to instantiate the controller field by using the static StartDevice method of the DeviceController class. Pass the value in the measurementType field as the parameter to the StartCollecting method.

Your code should resemble the following code example.

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
}
```