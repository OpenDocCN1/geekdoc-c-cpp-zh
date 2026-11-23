Once started, the service initialization reads the extras that were passed in the intent that started the service. In the intent, the caller must set the latitude, longitude, and radius for the proximity alert. These values define the proximity alert in the same way that they would for LocationManager.addProximityAlert(). In the example app, these extras are set in the else clause of ProximityAlertActivity.onSetProximityAlertClick().

Once the member data is initialized, the service attempts to determine if the device is within the target area or outside the target area by calling LocationManager.getLastLocation() for each activated location provider. The accuracy of each provider’s last location is compared. The location with the best accuracy is used to determine if the device is currently in the target area.

The LocationManager.getLastLocation() method should not be used blindly. Although the method is a convenient way to get location information immediately, the location information that is returned is cached. This may result in stale location data if the device has not received any location updates for a long period of time. It is possible for a user to turn off all location providers and then move several miles away before re-enabling the providers. To combat the possibility of stale data, the service checks the time on each cached location returned from LocationManager.getLastLocation() via the Location.getTime() method. If the location was received within the last three hours, it is probably safe to use in this case.

Once the service is started, it starts receiving location updates from the network provider as often as the device can supply them. Because the service implements LocationListener, it needs to implement the onLocationChanged() method. This is where the core business logic is located. onLocationChanged() is displayed in Listing 4-8.

# LISTING 4-8: ProximityAlertService.onLocationChanged() and ProximityAlertService.getDistance()

```
@Override
public void onLocationChanged(Location location)
{
    float distance = getDistance(location);
    if (distance <= radius && !inProximity)
    {
        inProximity = true;
        Log.d(TAG, "Entering Proximity");
        Intent intent =
            new Intent(ProximityPendingIntentFactory.PROXIMITY_ACTION);
        intent.putExtra(LocationManager.KEY_PROXIMITY_ENTERING, true);
        sendBroadcast(intent);
    }
    else if (distance > radius && inProximity)
    {
        inProximity = false;
        Log.d(TAG, "Exiting Proximity");
        Intent intent =
            new Intent(ProximityPendingIntentFactory.PROXIMITY_ACTION);
        intent.putExtra(LocationManager.KEY_PROXIMITY_ENTERING, true);
    }
```