```
```java
@Override
protected void onResume()
{
    super.onResume();
    Log.d(TAG, "ON RESUME was listening: " + wasListeningForActivation);
    if (wasListeningForActivation)
    {
        startActivator();
    }
}
```
```

```
```java
// Note: onDestroy not needed since the activator was
// stopped during onPause()

// if the activity was destroyed these two methods are needed
// to restore when listening
@Override
protected void onSaveInstanceState(Bundle outState)
{
    outState.putBoolean(WAS_LISTENING_STATE, isListeningForActivation);
    Log.d(TAG, "saved state: " + isListeningForActivation);
    super.onSaveInstanceState(outState);
}
```
```

```
```java
@Override
protected void onRestoreInstanceState(Bundle savedInstanceState)
{
    wasListeningForActivation =
        savedInstanceState.getBoolean(WAS_LISTENING_STATE);
    Log.d(TAG, "restored state: " + wasListeningForActivation);
    super.onRestoreInstanceState(savedInstanceState);
}
```
```

SpeechActivatorStartStop shows how to run a SpeechActivator within an Activity. The next several sections discuss how to implement various SpeechActivators.

# # Activating Speech Recognition with Movement Detection

To activate speech recognition using movement, users move their device with sufficient acceleration. Movement requires hands to operate, but users do not have to touch the screen. Therefore, speech activation using movement can be faster than activating using a button because it does not require a user's eyes to find the button on the screen. The user can just pick up the device and move it.

To implement movement detection, you need several classes:

+   - MovementActivator (Listing 19-4): Implements SpeechActivator.
+   - MovementDetectionListener (Listing 19-5): Callback from AccelerationEventListener.
+   - MovementDetector (see Chapter 8): Starts and stops the sensors just as in DetermineMovementActivity from Chapter 8.
+   - AccelerationEventListener (see Chapter 8): Processes the sensor data to determine if movement occurred.