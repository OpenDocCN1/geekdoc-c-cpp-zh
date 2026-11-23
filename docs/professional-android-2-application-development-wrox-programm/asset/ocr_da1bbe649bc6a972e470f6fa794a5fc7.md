4.2. Then add a new menu identifier before modifying the onCreateOptionsMenu handler to add the new Menu item. It should use the text defined in Step 4.1, and when selected it should fire an Intent to explicitly start the EarthquakeMap Activity.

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

5. Now create a new EarthquakeOverlay class that extends Overlay. It will draw the position and magnitude of each earthquake on the Map View.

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

5.1. Add a new constructor that accepts a Cursor to the current earthquake data, and store that Cursor as an instance variable.

```
Cursor earthquakes = null;

public EarthquakeOverlay(Cursor cursor, ContentResolver resolver) {
    super();
}
    earthquakes = cursor;
}
```