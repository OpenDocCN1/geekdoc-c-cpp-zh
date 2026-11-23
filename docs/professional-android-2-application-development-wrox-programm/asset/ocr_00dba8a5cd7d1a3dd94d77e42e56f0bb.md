+   5. When running, your Activity should look like Figure 8-2.

![](bbox=[0.565, 0.102, 0.878, 0.238])

# Tracking Movement

Most location-sensitive applications will need to be reactive to user movement. Simply polling the Location Manager will not force it to get new updates from the Location Providers.

Use the requestLocationUpdates method to get updates whenever the current location changes, using a LocationListener. Location Listeners also contain hooks for changes in a provider’s status and availability.

The requestLocationUpdates method accepts either a specific Location Provider name or a set of Criteria to determine the provider to use.

To optimize efficiency and minimize cost and power use, you can also specify the minimum time and the minimum distance between location change updates.

Listing 8-2 shows the skeleton code for requesting regular updates based on a minimum time and distance.

```
LISTING 8-2: Requesting location updates

String provider = LocationManager.GPS_PROVIDER;
int t = 5000; // milliseconds
int distance = 5; // meters

LocationListener myLocationListener = new LocationListener() {
    public void onLocationChanged(Location location) {
    // Update application based on new location.
    }

    public void onProviderDisabled(String provider) {
    // Update application if provider disabled.
    }

    public void onProviderEnabled(String provider) {
    // Update application if provider enabled.
    }

    public void onStatusChanged(String provider, int status,
    Bundle extras) {
    // Update application if provider hardware status changed.
    }
};

locationManager.requestLocationUpdates(provider, t, distance,
myLocationListener);
```

When the minimum time and distance values are exceeded, the attached Location Listener will execute its onLocationChanged event.