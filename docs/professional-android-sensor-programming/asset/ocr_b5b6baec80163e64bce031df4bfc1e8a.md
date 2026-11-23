specifies the name of the location provider that was either enabled or disabled. The String provider name can be matched to the static constants in LocationManager to determine which provider had its state changed. These methods work well with LocationManager.getProviders(), which can be used to initially register providers that are currently enabled and dynamically add or remove more providers as they are enabled or disabled when onProviderEnabled() or onProviderDisabled() is called.

# onStatusChanged()

The onStatusChanged() method is called when a provider either goes offline or comes back online. This is a different scenario than in the previous section where the user enabled or disabled the provider. In this scenario, the user has not changed the location settings; instead, the status of the actual provider has changed.

The parameters to this method are a string that represents the provider, an int representing the current status, and a Bundle that has optional data. The provider name is the same string that is passed to both onProviderEnabled() and onProviderDisabled(). The status will be one of the three values listed in Table 2-3.

| VALUE | STATUS |
| :--- | :--- |
| LocationProvider.OUT_OF_SERVICE | The LocationProvider is currently offline and probably will not come back online anytime soon. |
| LocationProvider.TEMPORARILY_UNAVAILABLE | The LocationProvider is currently offline and should come back online soon. |
| LocationProvider.AVAILABLE | The LocationProvider is currently online. |

The Bundle parameter contains optional provider-specific information. For example, a bundle for the GPS provider will contain the number of satellites used to come up with the location update.

# Obtaining a Handle to LocationManager

Because the LocationManager is the front door into the location service, the app needs to get a reference to it. This is done with a call to Activity.getSystemService(LOCATION_SERVICE). This is generally done in the onCreate() method of an Activity because multiple calls to the LocationManager throughout the lifetime of an Activity are common. Because the onCreate() method is the first method to be called in an activity's life cycle, it is appropriate to acquire the location manager reference here. For the example app in this chapter, the remainder of the onCreate() method is spent retrieving references to the UI views that will hold and present the location data. Listing 2-2 shows the implementation for the onCreate() method.