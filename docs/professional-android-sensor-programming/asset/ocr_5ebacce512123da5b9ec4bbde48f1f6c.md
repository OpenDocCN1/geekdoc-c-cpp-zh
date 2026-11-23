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