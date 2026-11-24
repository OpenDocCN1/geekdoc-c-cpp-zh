![](bbox=[0.085, 0.105, 0.92, 0.62])

# Figure 4-41 ViewPort synchronous serial communication.

+   - Add a 400 element frame array.
+   - Declare the QuickSample object along with the Conduit object.
+   - Add the following vp.register call before the vp.share call.

```
' Test Gyro with ViewPort.spin
.
.
.
VAR
long frame[400]     ' Stores measurements of INA port
```