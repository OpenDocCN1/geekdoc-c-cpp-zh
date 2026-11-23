# 5.2.

Create a new refreshQuakeLocations method that iterates over the results Cursor and extracts the location of each earthquake, extracting the latitude and longitude before storing each coordinate in a List of GeoPoints.

```
ArrayList<GeoPoint> quakelocations;

private void refreshQuakeLocations() {
    if (earthquakes.moveToFirst()) {
        do {
            Double lat =
                getFloat(EarthquakeProvider.LATITUDE_COLUMN) * 1E6;
            Double lng =
                getFloat(EarthquakeProvider.LONGITUDE_COLUMN) * 1E6;

            GeoPoint geoPoint = new GeoPoint((int)lat.intValue(),
                    (int)lng.intValue());

            quakelocations.add(geoPoint);
        } while(earthquakes.moveToNext());
    }
}
```

# 5.3.

Call refreshQuakeLocations from the Overlay’s constructor. Also register a DataSetObserver on the results Cursor that refreshes the Earthquake Location list if a change in the Earthquake Cursor is detected.

```
public EarthquakeOverlay(Cursor cursor) {
    super();
    earthquakes = cursor;

    quakeLocations = new ArrayList<GeoPoint>();
    refreshQuakeLocations();
    earthquakes.registerDataSetObserver(new DataSetObserver() {
        @Override
        public void onChanged() {
            refreshQuakeLocations();
        }
    });
}
```

# 5.4.

Complete the EarthquakeOverlay by overriding the draw method to iterate over the list of GeoPoints, drawing a marker at each earthquake location. In this example a simple red circle is drawn, but you could easily modify it to include additional information, such as by adjusting the size of each circle based on the magnitude of the quake.

```
int rad = 5;

@Override
public void draw(Canvas canvas, MapView mapView, boolean shadow) {
    Projection projection = mapView.getProjection();

    // Create and setup your paint brush
    Paint paint = new Paint();
    paint.setARGB(250, 255, 0, 0);
    paint.setAntiAlias(true);
    paint.setFakeBoldText(true);
```