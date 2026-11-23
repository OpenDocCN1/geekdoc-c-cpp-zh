![](bbox=[0.146, 0.106, 0.822, 0.417])

# FIGURE 8-1

> Most GPS systems record track-files using GPX, while KML is used extensively online to define geographic information. You can handwrite your own KML file or generate one by using Google Earth to find directions between two locations.

All location changes applied using the DDMS Location Controls will be applied to the GPS receiver, which must be enabled and active.

> Note that the GPS values returned by getLastKnownLocation will not change unless at least one application has requested location updates.

# SELECTING A LOCATION PROVIDER

Depending on the device, there may be several technologies that Android can use to determine the current location. Each technology, or Location Provider, will offer different capabilities, including differences in power consumption, monetary cost, accuracy, and the ability to determine altitude, speed, or heading information.

To get an instance of a specific provider, call getProvider, passing in the name:

```
String providerName = LocationManager.GPS_PROVIDER;
LocationProvider gpsProvider;
gpsProvider = LocationManager.getProvider(providerName);
```

This is generally useful only for determining the abilities of a particular provider. Most Location Manager methods require only a provider name to perform location-based services.