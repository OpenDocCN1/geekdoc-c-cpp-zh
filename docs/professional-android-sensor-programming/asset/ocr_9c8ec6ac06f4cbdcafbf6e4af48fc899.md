```
```java
LISTING 9-11 (continued)

sensor,
SensorManager.SENSOR_DELAY_NORMAL);
}

@Override
protected void onPause() {
    super.onPause();
    sensorManager.unregisterListener(this);
    locationManager.removeUpdates(this);
}

@Override
public void onSensorChanged(SensorEvent event)
{
    float altitude;
    currentBarometerValue = event.values[0];

    double currentTimestamp = event.timestamp / NS_TO_MS_CONVERSION;
    double elapsedTime = currentTimestamp - lastBarometerAltitudeTimestamp;
    if (lastBarometerAltitudeTimestamp == -1 || elapsedTime > TIMEOUT)
    {
        altitude = SensorManager
                .getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE,
                        currentBarometerValue);
        barometerAltitudeView.setText(String.valueOf(altitude));
    }

    if (mslp != null)
    {
        altitude = SensorManager.getAltitude(mslp,
                currentBarometerValue);
        mslpBarometerAltitudeView.setText(String.valueOf(altitude));
        mslpView.setText(String.valueOf(mslp));
    }

    lastBarometerAltitudeTimestamp = (long) currentTimestamp;
}

@Override
public void onAccuracyChanged(Sensor sensor, int accuracy)
{
    // no-op
}

@Override
public void onLocationChanged(Location location)
{
    if (LocationManager.GPS_PROVIDER.equals(location.getProvider()))
```
```