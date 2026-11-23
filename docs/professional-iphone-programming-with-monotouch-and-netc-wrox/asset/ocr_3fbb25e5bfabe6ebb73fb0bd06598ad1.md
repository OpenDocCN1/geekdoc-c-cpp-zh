This code needs to be placed within a view controller. This code indicates if a view controller supports the specified orientation. By default, this method returns a true for the Portrait orientation. If the application needs to support other orientations, the method should be overridden.

# READING THE PROXIMITY SENSOR

Users think of the iPhone as an iPod, web browser, app device, and sometimes a phone. The phone can be the least thought of feature of the iPhone for a software developer. The iPhone has a proximity sensor, which is used within the iPhone OS to deactivate the screen and the display when the iPhone is held up to the user’s car to make a phone call.

When an application is running, there may be situations when it needs to perform the same type of operation. The iPhone’s proximity sensor is exposed to a developer through the UIDevice class. A notification can be set up on the proximity sensor as shown in Listing 9-5.

```
LISTING 9-5: Reading the proximity sensor

UIDevice.CurrentDevice.ProximityMonitoringEnabled = true;
NSNotificationCenter.DefaultCenter.AddObserver(
    "UIDeviceProximityStateDidChangeNotification",
    delegate (
    ProximityLabel.Text = UIDevice.CurrentDevice.ProximityState.ToString();
    ));

Found in the DeviceSupport/Main.cs file of the download
```

The proximity sensor is not available in all iPhones. To test for it, the following code will enable the proximity sensor.

```
UIDevice.CurrentDevice.ProximityMonitoringEnabled = true;
if ( UIDevice.CurrentDevice.ProximityMonitoringEnabled == true ) {
    // Place code here.
    // This code will test for the proximity sensor.
    // If the code detects the proximity sensor, the
    // code within the if statement is executed.
}
```

If, after enabling the proximity sensor, the value of ProximityState is still false, the proximity sensor is not available on the device. Figure 9-4 shows the cropped output of the proximity sensor after it has moved away from a user’s face.

![](bbox=[0.75, 0.72, 0.88, 0.77])

> The ProximityState returns a Boolean value. If the value is true, the device is near the user’s face. If the value of ProximityState is false, the device is not near the user’s face.