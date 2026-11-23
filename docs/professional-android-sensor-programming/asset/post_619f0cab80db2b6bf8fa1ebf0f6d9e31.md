
```
sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER),
        RATE);

sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
        RATE);
}
else if (selectedSensorId == R.id.gravityMagnetometer)
{
    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
        RATE);

    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
        RATE);
}
else if ((selectedSensorId == R.id.gravitySensor))
{
    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
        RATE);
}
else
{
    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR),
        RATE);
}

// Update the label with the currently selected sensor
RadioButton selectedSensorRadioButton =
        (RadioButton) findViewById(selectedSensorId);
selectedSensorValue.setText(selectedSensorRadioButton.getText());
}
```

code snippet DetermineOrientationActivity.java

Notice that the method first makes a call to SensorManager.unregister() to turn off any sensor updates that may already be registered. This is done so that the users can change the method used to determine the orientation as often as they desire and the app will respond appropriately.

Because updateSelectedSensor() registers the current instance of DetermineOrientationActivity, the class must implement SensorEventListener and contain implementation for both onSensorChanged() and onAccuracyChanged().

This implementation for determining the device's orientation does not use the sensor accuracy, so the implementation of onAccuracyChanged() is left blank other than a logging comment.

The onSensorChanged() method must process SensorEvents from multiple different sensors. The actual sensor data that is received is dependent on the user's selection. Because the sensor registrations are updated when the user selects a different sensor, the onSensorChanged() method does not need to concern itself with what the user's selection. The method will receive only the relevant sensor data.

The sensor data is located in the SensorEvent.values array. Because the data can represent different quantities depending on what sensor generated it, onSensorChanged() must determine the source of the data before it can determine how to process the data.

## Processing Gravity Sensor Data

For the gravity sensor, the SensorEvent.values array contains the magnitude of gravity as applied to the X, Y, and Z axes in the zeroth, first, and second slots in the array, respectively. Because the Z axis goes through the screen of the device and out of the back of the device, the code needs to use the third (offset 2) value in the array. When the device is on its back, the force of gravity being applied to the Z axis should equal the 1 G (9.8 m/sec²), which is stored in the constant SensorManager.STANDARD_GRAVITY. When the phone is on its face, the force of gravity on the Z axis should be –1 * SensorManager.STANDARD_GRAVITY (–9.8 m/sec²). However, remember that the sensor does generate a fair amount of noise, causing the actual values reported by the sensor to fluctuate. To combat the noise, the app uses a value of SensorManager.STANDARD_GRAVITY/2 as the threshold for determining if the device is face up or face down. This provides the added bonus of allowing the user to trigger the face-up and face-down handlers without the device being perfectly parallel to the ground, making it easier for the user to get the triggers to fire.

The code snippet that processes the gravity sensor data is presented in Listing 7-4.

```
LISTING 7-4: Determining orientation with the gravity sensor
private static final double GRAVITY_THRESHOLD =
SensorManager.STANDARD_GRAVITY / 2;
...
case Sensor.TYPE_GRAVITY:
...
if (event.values[2] >= GRAVITY_THRESHOLD)
{
onFaceUp();
}
else if (event.values[2] <= (GRAVITY_THRESHOLD * -1))
{
onFaceDown();
}
...
break;
...
code snippet DetermineOrientationActivity.java
```

## Processing Accelerometer and Magnetic Field Data

The values from the accelerometer and the magnetic sensors are passed to SensorManager.getRotationMatrix() to generate a rotation matrix that is used as input to SensorManager.getOrientation() to produce the device orientation.

Because both sets of values are needed to determine the device orientation, DetermineOrientationActivity maintains the most recent array of values from both sensors as member data for the class. When reading sensor data that may not be consumed before a subsequent call to onSensorChanged(), it is important to copy the event.values instead of just assigning another reference. This is because app code does not “own” the SensorEvent and cannot be sure that the values will not be changed. Cloning the event.values array ensures that app code will maintain the value of the event.values array passed to onSensorChanged() even if it should be overwritten by Android.

When onSensorChanged() is called with updated sensor information from either the accelerometer or the magnetic sensor, the method updates the correct member data to generate a rotation matrix with a call to generateRotationMatrix(). Once the rotation matrix is computed, it is passed to determineOrientation(), which computes the orientation. Being dependent on sensor data from two different sources can make using SensorManager.getOrientation() less convenient than using data from a single sensor (like the gravity sensor) to detect simple device orientation changes.

Listing 7-5 shows the implementation for generateRotationMatrix(). The method uses the latest accelerometer and magnetometer values to compute a rotation matrix only if both sets of values have been populated with sensor data.

```
LISTING 7-5: generateRotationMatrix()

private float[] generateRotationMatrix()
{
    float[] rotationMatrix = null;

    if (accelerationValues != null && magneticValues != null)
    {
        rotationMatrix = new float[16];
        boolean rotationMatrixGenerated =
        SensorManager.getRotationMatrix(rotationMatrix,
        null,
        accelerationValues,
        magneticValues);

        if (!rotationMatrixGenerated)
        {
            Log.w(TAG, getString(R.string.rotationMatrixGenFailureMessage));
            rotationMatrix = null;
        }
    }

    return rotationMatrix;
}
```

After verifying that accelerationValues and magneticValues (which are updated in onSensorChanged()) are non-null, generateRotationMatrix() passes the acceleration and magnetic value arrays to SensorManager.getRotationMatrix(). The initial null check of the acceleration and magnetic values ensures that they both have been updated in onSensorChanged(), meaning that the class has received data from both sensors. The call to SensorManager.getRotationMatrix() takes four parameters. The first two parameters are float arrays that hold the computed rotation matrix and the inclination matrix. For this app, null is passed for the inclination matrix (parameter two) because those values are not needed. The third and fourth parameters are the acceleration and magnetic values that were set in the onSensorChanged() method.

Once the call to getRotationMatrix() returns, the array passed as the first parameter will contain the rotation matrix that can be used to compute the device orientation. It is good practice to check the return value of getRotationMatrix(). If a value of false is returned, the output arrays will be left untouched.

## Processing Rotation Vector Data

The sensor data received from the rotation vector sensor gets processed in much the same way as the data from the accelerometer and magnetometer. The major differences are that there is only one sensor used, eliminating the need to preserve cloned member data, and the rotation matrix is generated differently.

The complete implementation for onSensorChanged(), which processes the SensorEvents for the accelerometer and the gravity and magnetic field sensors, is shown in Listing 7-6.

```
LISTING 7-6: DetermineOrientationActivity.onSensorChanged()

@Override
public void onSensorChanged(SensorEvent event)
{
    float[] rotationMatrix;

    switch (event.sensor.getType())
    {
        case Sensor.TYPE_GRAVITY:
            sensorXLabel.setText(R.string.xAxisLabel);
            sensorXValue.setText(String.valueOf(event.values[0]));

            sensorYLabel.setText(R.string.yAxisLabel);
            sensorYValue.setText(String.valueOf(event.values[1]));

            sensorZLabel.setText(R.string.zAxisLabel);
            sensorZValue.setText(String.valueOf(event.values[2]));

            sensorRLabel.setVisibility(View.VISIBLE);
            sensorValue.setVisibility(View.VISIBLE);
            sensorZLabel.setVisibility(View.VISIBLE);
            sensorZValue.setVisibility(View.VISIBLE);

            if (selectedSensorId == R.id.gravitySensor)
            {
                if (event.values[2] >= GRAVITY_THRESHOLD)
                {
```
