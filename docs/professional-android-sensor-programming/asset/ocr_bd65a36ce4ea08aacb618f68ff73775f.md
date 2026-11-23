```
startReadingAccelerationData();
}
else
{
stopReadingAccelerationData();
}
}
```

The plotting operation is started in the startReadingAcceleration() method, which is shown in Listing 8-2. In Listing 8-2, the member variable sensorSelector is a reference to the RadioGroup that allows the user to select the desired sensor. The member variable useHighPassFilter reflects whether the user has checked the Use High-Pass Filter on the main screen of the activity (see Figure 8-1).

# LISTING 8-2: Initialize the AccelerationSensorEventListeners

```
private void startReadingAccelerationData()
{
    if ((readingAccelerationData)
    {
        // Clear any plot that may already exist on the chart
        xyPlot.clear();
        xyPlot.redraw();
        // Disable UI components so they cannot be changed while plotting
        for (int i = 0; i < sensorSelector.getChildCount(); i++)
        {
            sensorSelector.getChildAt(i).setEnabled(false);
        }
        ttsNotificationsCheckBox.setEnabled(false);
        highPassFilterCheckBox.setEnabled(false);
        // Data files are stored on the external cache directory so they can
        // be pulled off of the device by the user
        File accelerometerDataFile =
            new File(getExternalCacheDir(), "accelerometer.csv");
        File linearAccelerationDataFile =
            new File(getExternalCacheDir(), "linearAcceleration.csv");
        if (selectedSensorType == SENSOR_TYPE_ACCELEROMETER)
        {
            xyPlot.setTitle("sensor: TYPE_ACCELEROMETER");
            accelerometerListener =
                new AccelerationEventListener(xyPlot,
                    useHighPassFilter,
                    accelerometerDataFile,
                    useTtsNotification ? tts : null,
                    ttsParams,
                    getString(R.string.movementDetectedText));
        }
```