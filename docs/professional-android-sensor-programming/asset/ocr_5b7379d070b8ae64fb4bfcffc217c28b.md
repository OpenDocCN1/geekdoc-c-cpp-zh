# LISTING 5-4: DETERMINING DEVICE ORIENTATION

```
private SensorManager sm;
private float[] accelVals;
private float[] magVals;
private float[] rotationMatrix = new float[16];
private float[] orientationVals = new float[3];
/*
 * Construct the SensorManager objects and register sensor listeners. Not
 * show here.
 */
// Sensor reading
public void onSensorChanged(SensorEvent event)
{
    switch (event.sensor.getType())
    {
    case Sensor.TYPE_ACCELEROMETER:
    {
        accelVals = event.values.clone();
        break;
    }
    case Sensor.TYPE_MAGNETIC_FIELD:
    {
        magVals = event.values.clone();
        break;
    }
    }
    SensorManager.getRotationMatrix(rotationMatrix, null, accelVals,
    magVals);
    SensorManager.getOrientation(rotationMatrix, orientationVals);
    // Optionally convert the result from radians to degrees
    orientationVals[0] = (float) Math.toDegrees(orientationVals[0]);
    orientationVals[1] = (float) Math.toDegrees(orientationVals[1]);
    orientationVals[2] = (float) Math.toDegrees(orientationVals[2]);
});
```

The code in Listing 5-4 passes the accelerometer and magnetometer measurements into
getRotationMatrix(), which populates rotation Matrix. The generated rotation matrix is then
passed into getOrientation() to get yaw, pitch, and roll. In most cases (but not in this example),
an app may need to check that getRotationMatrix() returns true — it will return true if it suc-
ceeded and false if it failed.

For this example, the call to getRotationMatrix() is passed a null inclination matrix as the second
parameter. This is because the inclination matrix is not needed for the calculation and this can save
execution time.