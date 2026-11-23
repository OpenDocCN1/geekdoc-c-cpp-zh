You can request multiple location updates pointing to different Location Listeners and using different minimum thresholds. A common design pattern is to create a single listener for your application that broadcasts Intents to notify other components of location changes. This centralizes your listeners and ensures that the Location Provider hardware is used as efficiently as possible.

To stop location updates, call removeUpdates, as shown in the following code. Pass in the Location Listener instance you no longer want to have triggered.

```
locationManager.removeUpdates(myLocationListener);
```

Most GPS hardware incurs significant power cost. To minimize this you should disable updates whenever possible in your application, especially when your application isn’t visible and location changes are being used to update an Activity’s user interface. You can improve performance further by making the minimum time between updates as long as possible.

Privacy is also a factor when your application tracks the user location. Ensure that your application is using the device location data in a way that respects the user’s privacy by:

+   - Only tracking location when necessary for your application
+   - Notifying users of when you are tracking their locations, and how that location information is being used and stored
+   - Allowing users to disable location updates, and respecting the system settings for LBS preferences.

# Updating Your Location in ‘Where Am I?’

In the following example, the Where Am I? project is enhanced to track your current location by listening for location changes. Updates are restricted to one every two seconds, and only when movement of more than 10 meters has been detected.

Rather than explicitly selecting the GPS provider, in this example you’ll create a set of Criteria and let Android choose the best provider available.

+   1. Start by opening the whereAmI Activity in the Where Am I? project. Update the onCreate method to find the best Location Provider that features high accuracy and draws as little power as possible.

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);

    LocationManager locationManager;
    String context = Context.LOCATION_SERVICE;
    locationManager = (LocationManager)getSystemService(context);

    Criteria criteria = new Criteria();
    criteria.setAccuracy(Criteria.ACCURACY_FINE);
```