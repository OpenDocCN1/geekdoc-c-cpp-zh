```
currentAcceleration = Math.abs((float) (a-calibration));
if (currentAcceleration > maxAcceleration)
maxAcceleration = currentAcceleration;
}
```

+   4. Update the onCreate method to register your new Listener for accelerometer updates using the SensorManager. Take the opportunity to get a reference to the two Text Views:

```
@Override
public void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout.main);
accelerationTextView = (TextView) findViewById(R.id.acceleration);
maxAccelerationTextView = (TextView) findViewById(R.id.maxacceleration);
sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
Sensor accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
sensorManager.registerListener(sensorEventListener,
accelerometer,
SensorManager.SENSOR_DELAY_FASTEST);
}
```

+   5. The accelerometers can be very sensitive, so updating the Text Views for every detected acceleration change can be very expensive. Instead, create a new updateGUI method that synchronizes with the GUI thread based on a Timer before updating the Text Views:

```
private void updateGUI() {
runOnUiThread(new Runnable() {
public void run() {
String currentG = currentAcceleration/SensorManager.STANDARD_GRAVITY
+ "Gs";
accelerationTextView.setText(currentG);
accelerationTextView.invalidate();
String maxG = maxAcceleration/SensorManager.STANDARD_GRAVITY + "Gs";
maxAccelerationTextView.setText(maxG);
maxAccelerationTextView.invalidate();
}});
});
```

+   6. Finally, update the onCreate method to start a timer that's used to update the GUI every 100ms:

```
@Override
public void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout.main);
accelerationTextView = (TextView) findViewById(R.id.acceleration);
maxAccelerationTextView = (TextView) findViewById(R.id.maxacceleration);
sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
```