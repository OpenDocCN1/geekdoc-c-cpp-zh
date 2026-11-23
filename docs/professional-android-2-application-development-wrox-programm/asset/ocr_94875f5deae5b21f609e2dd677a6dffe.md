```
magnitude =
lastEarthquake.getString(EarthquakeProvider.MAGNITUDE_COLUMN);
details =
lastEarthquake.getString(EarthquakeProvider.DETAILS_COLUMN);
}
finally {
lastEarthquake.close();
}
}
}
```

# 5.4. Create a new RemoteViews object to set the text displayed by the widget's Text View elements to show the magnitude and location of the last quake:

```
public void updateQuake(Context context,
AppWidgetManager appWidgetManager,
int[] appWidgetIds) {

Cursor lastEarthquake;
ContentResolver cr = context.getContentResolver();
lastEarthquake = cr.query(EarthquakeProvider.CONTENT_URI,
null, null, null, null);

String magnitude = "--";
String details = "-- None --";

if (lastEarthquake != null) {
try {
if (lastEarthquake.moveToFirst()) {
magnitude =
lastEarthquake.getString(EarthquakeProvider.MAGNITUDE_COLUMN);
details =
lastEarthquake.getString(EarthquakeProvider.DETAILS_COLUMN);
}
finally {
lastEarthquake.close();
}
}
}

final int N = appWidgetIds.length;
for (int i = 0; i < N; i++) {
int appWidgetId = appWidgetIds[i];
RemoteViews views = new RemoteViews(context.getPackageName(),
R.layout.quake_widget);
views.setTextViewText(R.id.widget_magnitude, magnitude);
views.setTextViewText(R.id.widget_details, details);
appWidgetManager.updateAppWidget(appWidgetId, views);
}
}
```