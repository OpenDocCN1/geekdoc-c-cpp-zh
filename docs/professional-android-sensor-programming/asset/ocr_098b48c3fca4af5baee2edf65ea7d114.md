| TYPE | NAME | EXPLANATION |
|---|---|---|
| double | latitude | Latitude coordinate. |
| double | longitude | Longitude coordinate. |
| float | radius | The radius (in meters) around the location that should trigger a proximity alert. |
| long | expiration | The time limit for the expiration. After the given amount of time, the proximity alert will no longer be triggered. A value of –1 indicates that the proximity alert has no expiration. |
| PendingIntent | intent | The intent to broadcast when the proximity alert is triggered. |

# LISTING 4-3: Clearing a proximity alert

```
public void onClearProximityAlertClick(View view)
{
    if (androidProximityTypeRadioButton.isChecked())
    {
        locationManager.removeProximityAlert(pendingIntent);
    }

    setProximityAlert.setEnabled(true);
    clearProximityAlert.setEnabled(false);
}
```

One thing to note in Listing 4-3 is the pendingIntent that is passed to removeProximityAlert(). That is the same intent that was used to create the proximity alert. Because the intent needs to be used in multiple areas through the class, it is created in the onCreate() method and stored in a member variable. Listing 4-4 shows the implementation of the onCreate() method and the creation of the PendingIntent that is used to both set and clear the proximity alert.

# LISTING 4-4: onCreate() that creates and sets the PendingIntent used by the proximity alert

```
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.proximity_alert);

    locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);

    pendingIntent = ProximityPendingIntentFactory.createPendingIntent(this);
```