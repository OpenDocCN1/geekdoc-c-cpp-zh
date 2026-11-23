By default the Map View will show the standard street map, as shown in Figure 8-4. In addition, you can choose to display satellite view, Street View, and expected traffic, as shown in the following code snippet:

```
mapView.setSatellite(true);
mapView.setStreetView(true);
mapView.setTraffic(true);
```

You can also query the Map View to find the current and maximum available zoom levels, as well as the center point and currently visible longitude and latitude span (in decimal degrees). The latter (shown in the following snippet) is particularly useful for performing geographically limited Geocoder lookups:

```
int maxZoom = mapView.getMaxZoomLevel();
GeoPoint center = mapView.getMapCenter();
int latSpan = mapView.getLatitudeSpan();
int longSpan = mapView.getLongitudeSpan();
```

You can also optionally display the standard map zoom controls using the setBuiltInZoomControls method.

```
mapView.setBuiltInZoomControls(true);
```

# Using the Map Controller

Use the Map Controller to pan and zoom a MapView. You can get a reference to a MapView’s controller using getController().

```
MapController mapController = myMapView.getController();
```

Map locations in the Android mapping classes are represented by GeoPoint objects, which contain latitude and longitude measured in microdegrees. To convert degrees to microdegrees, multiply by 1E6 (1,000,000).

Before you can use the latitude and longitude values stored in the Location objects returned by location-based services, you’ll need to convert them to microdegrees and store them as GeoPoints.

```
Double lat = 37.422006*1E6;
Double lng = -122.084095*1E6;
GeoPoint point = new GeoPoint(lat.intValue(), lng.intValue());
```

Re-center and zoom the Map View using the setCenter and setZoom methods available on the Map View and MapController.

```
mapController.setCenter(point);
mapController.setZoom(1);
```

When you are using setZoom, 1 represents the widest (or most distant) zoom and 21 the tightest (nearest) view.

![](bbox=[0.58, 0.1, 0.88, 0.54])

FIGURE 8-4