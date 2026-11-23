
- 4.2. Then add a new menu identifier before modifying the onCreateOptionsMenu handler to add the new Menu item. It should use the text defined in Step 4.1, and when selected it should fire an Intent to explicitly start the EarthquakeMap Activity.

```
static final private int MENU_EARTHQUAKE_MAP = Menu.FIRST+2;

@Override
public boolean onCreateOptionsMenu(Menu menu) {
    super.onCreateOptionsMenu(menu);

    menu.add(0, MENU_UPDATE, Menu.NONE, R.string.menu_update);
    menu.add(0, MENU_PREFERENCES, Menu.NONE, Menu.NONE)
        .setIcon(R.string.menu_preferences);

    Intent startMap = new Intent(this, EarthquakeMap.class);
    menu.add(0, MENU_EARTHQUAKE_MAP,
             Menu.NONE, R.string.menu_earthquake_map).setIntent(startMap);

    return true;
}
```

- 5. Now create a new EarthquakeOverlay class that extends Overlay. It will draw the position and magnitude of each earthquake on the Map View.

```
package com.paad.earthquake;

import java.util.ArrayList;

import android.database.Cursor;
import android.database.DataSetObserver;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.graphics.Point;
import android.graphics.RectF;

import com.google.android.maps.GeoPoint;
import com.google.android.maps.MapView;
import com.google.android.maps.Overlay;
import com.google.android.maps.Projection;

public class EarthquakeOverlay extends Overlay {
    @Override
    public void draw(Canvas canvas, MapView mapView, boolean shadow) {
        Projection projection = mapView.getProjection();

        if (shadow == false) {
            // TODO: Draw earthquakes
        }
    }
}
```

- 5.1. Add a new constructor that accepts a Cursor to the current earthquake data, and store that Cursor as an instance variable.

```
Cursor earthquakes = null;

public EarthquakeOverlay(Cursor cursor, ContentResolver resolver) {
    super();
    earthquakes = cursor;
}
```

### 5.2.

Create a new refreshQuakeLocations method that iterates over the results Cursor and extracts the location of each earthquake, extracting the latitude and longitude before storing each coordinate in a List of GeoPoints.

```
ArrayList<GeoPoint> quakeLocations;

private void refreshQuakeLocations() {
    if (earthquakes.moveToFirst()) {
        do {
            Double lat =
                earthquakes.getFloat(EarthquakeProvider.LATITUDE_COLUMN) * 1E6;
            Double lng =
                earthquakes.getFloat(EarthquakeProvider.LONGITUDE_COLUMN) * 1E6;

            GeoPoint geoPoint = new GeoPoint((int)lat.intValue(),
                    (int)lng.intValue());

            quakeLocations.add(geoPoint);
        } while(earthquakes.moveToNext());
    }
}
```

### 5.3.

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

### 5.4.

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

    if (shadow == false) {
        for (GeoPoint point : quakeLocations) {
            Point myPoint = new Point();
            projection.toPixels(point, myPoint);
            RectF oval = new RectF(myPoint.x-rad, myPoint.y-rad,
                myPoint.x+rad, myPoint.y+rad);
            canvas.drawOval(oval, paint);
        }
    }
}
```

- 6. Return to the EarthquakeMap class. Within the onCreate method, create a Cursor that returns the earthquakes you want to display on the map. Use this Cursor to create a new EarthquakeOverlay before adding the new instance to the Map View’s list of Overlays.

```
Cursor earthquakeCursor;
```

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.earthquake_map);

    String earthquakeURI = EarthquakeProvider.CONTENT_URI;
    earthquakeCursor = getContentResolver().query(earthquakeURI,
        null, null, null,
        null);

    MapView earthquakeMap = (MapView)findViewById(R.id.map_view);
    EarthquakeOverlay eo = new EarthquakeOverlay(earthquakeCursor);
    earthquakeMap.getOverlays().add(eo);
}
```

- 7. Finally, override onResume to call requery on the Earthquake result set whenever this Activity becomes visible. Also, override onPause and onDestroy to optimize use of the Cursor resources.

```
@Override
public void onResume() {
    earthquakeCursor.requery();
    super.onResume();
}
```

```
@Override
public void onPause() {
    earthquakeCursor.deactivate();
    super.onPause();
}
```

```
@Override
public void onDestroy() {
    earthquakeCursor.close();
    super.onDestroy();
}
```

- 8. If you run the application and select Earthquake Map from the main menu, your application should appear as shown in Figure 8-7.

*All code snippets in this example are part of the Chapter 8 Earthquake project, available for download at Wrox.com.*

## SUMMARY

Location-based services, the Geocoder, and MapViews are available to create intuitive, location-aware applications that feature geographical information

This chapter introduced the Geocoder and showed how to perform forward and reverse geocoding lookups to translate between map coordinates and street addresses. You were introduced to location-based services, used to find the current geographical position of a device. You also used them to track movement and create proximity alerts.

Then you created interactive map applications. Using Overlays and Views you annotated MapViews with 2D graphics, as well as markers in the form of OverlayItems and Views (including View Groups and layouts).

In Chapter 9 you’ll learn how to work from the background. You’ll be introduced to the Service component and learn how to move processing onto background threads. To interact with the user while hidden from view, you’ll use Toasts to display transient messages and the Notification Manager to ring, vibrate, and flash the phone.

![](img/5eb9f29342b60beb1c2227e9ed685767_317_0.png)

FIGURE 8-7

## Working in the Background

### WHAT'S IN THIS CHAPTER?

- Creating, starting, and stopping Services
- Binding Services to Activities
- Setting Service priority to foreground
- Using AsyncTasks to manage background processing
- Creating background threads and using Handlers to synchronize with the GUI thread
- Displaying Toasts
- Using the Notification Manager to notify users of application events
- Creating insistent and ongoing Notifications
- Using Alarms to schedule application events

Android offers the `Service` class to create application components specifically to handle operations and functionality that should run invisibly, without a user interface.

Android accords Services a higher priority than inactive Activities, so they’re less likely to be killed when the system requires resources. In fact, should the run time prematurely terminate a Service that’s been started, it can be configured to restart as soon as sufficient resources become available. In extreme cases, the termination of a Service—such as an interruption in music playback—will noticeably affect the user experience, and in these cases a Service’s priority can be raised to the equivalent of a foreground Activity.

By using Services, you can ensure that your applications continue to run and respond to events, even when they’re not in active use.

Services run without a dedicated GUI, but, like Activities and Broadcast Receivers, they still execute in the main thread of the application’s process. To help keep your applications responsive,
