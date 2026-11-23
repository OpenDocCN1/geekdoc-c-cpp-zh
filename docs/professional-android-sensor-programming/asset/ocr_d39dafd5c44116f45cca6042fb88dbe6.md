```
preferences = getPreferences(MODE_PRIVATE);
androidProximityTypeRadioButton =
(RadioButton) findViewById(R.id.androidProximityAlert);

setProximityAlert = (Button) findViewById(R.id.setProximityAlert);
clearProximityAlert = (Button) findViewById(R.id.clearProximityAlert);
}
```

The app has now successfully added a proximity alert and will be notified when the device is within
the radius of the specified location. To receive the registered intent that will be broadcast, the app
needs to have a BroadcastReceiver.

# Responding to a Proximity Alert

Once set, a proximity alert broadcasts an intent when it detects that a device has either entered the
region defined by the location coordinates and the radius, or left that region. This means that to pro-
cess a proximity alert, the example app will need a broadcastreceiver that is configured to receive
the intent that was passed to LocationManager.addProximityAlert(). The broadcastreceiver
that is used in the example app extends the LocationBroadcastReceiver that was used in previous
chapters. Once again, the LocationBroadcastReceiver saves this app some trouble by determining
the why the intent was broadcast and which handler method should be invoked. Listing 4-5 shows the
implementation of the LocationBroadcastReceiver.onReceive() method and highlights the code
that is responsible for processing an Intent sent on behalf of a proximity alert.

# LISTING 4-5: LocationBroadcastReceiver.onReceive()

```
@Override
public void onReceive(Context context, Intent intent)
{
    Log.d(TAG, "Received Intent");

    if (intent.hasExtra(LocationManager.KEY_LOCATION_CHANGED))
    {
        Log.d(TAG, "* Received KEY_LOCATION_CHANGED*");

        Location location =
        (Location) intent.
        getExtras().
        get(LocationManager.KEY_LOCATION_CHANGED);

        onLocationChanged(context, location);
    }
    else if (intent.hasExtra(LocationManager.KEY_PROVIDER_ENABLED))
    {
        Log.d(TAG, "* Received KEY_PROVIDER_ENABLED*");

        if (intent.
        getExtras().
        getBoolean(LocationManager.KEY_PROVIDER_ENABLED))
        {
        onProviderEnabled(null);
    }
}
```