```
));
})
```

```
layout.findViewById(R.id.delayQI).setOnClickListener(new OnClickListener()
{
    @Override
    public void onClick(View v)
    {
        sensorManager.unregisterListener(SensorDisplayFragment.this);
        sensorManager.registerListener(SensorDisplayFragment.this,
            sensor,
            SensorManager.SENSOR_DELAY_UI);
    }
});
return layout;
}
```

```
public void displaySensor(Sensor sensor)
{
    if (BuildConfig.DEBUG)
    {
        Log.d(TAG, "display the sensor");
    }

    this.sensor = sensor;

    name.setText(String.getName());
    type.setText(String.valueOf(sensor.getType()));
    maxRange.setText(String.valueOf(sensor.getMaximumRange()));
    minDelay.setText(String.valueOf(sensor.getMinDelay()));
    power.setText(String.valueOf(sensor.getPower()));
    resolution.setText(String.valueOf(sensor.getResolution()));
    vendor.setText(String.valueOf(sensor.getVendor()));
    version.setText(String.valueOf(sensor.getVersion()));

    sensorManager.registerListener(this,
        sensor,
        SensorManager.SENSOR_DELAY_NORMAL);
}
```

```
@Override
public void onAccuracyChanged(Sensor sensor, int accuracy)
{
    switch(accuracy)
    {
        case SensorManager.SENSOR_STATUS_ACCURACY_HIGH:
            this.accuracy.setText("SENSOR_STATUS_ACCURACY_HIGH");
            break;
        case SensorManager.SENSOR_STATUS_ACCURACY_MEDIUM:
            this.accuracy.setText("SENSOR_STATUS_ACCURACY_MEDIUM");
            break;
        case SensorManager.SENSOR_STATUS_ACCURACY_LOW:
            this.accuracy.setText("SENSOR_STATUS_ACCURACY_LOW");
```