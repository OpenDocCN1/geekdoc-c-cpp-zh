# 6. Override the onUpdate handler to call updateQuake:

```
@Override
public void onUpdate(Context context,
        AppWidgetManager appWidgetManager,
        int[] appWidgetIds) {
    updateQuake(context, appWidgetManager, appWidgetIds);
}
```

Your widget is now ready to be used, and will update with new earthquake details when added to the home screen and once every 24 hours thereafter.

# 7. Now enhance the widget to update whenever the Earthquake Service you created in Chapter 8 has refreshed the earthquake database:

# 7.1. Start by updating the doRefreshEarthquakes method in the EarthquakeService to broadcast an Intent when it has completed:

```
public static String QUAKE_REFRESHED =
        "com.paad.earthquake.QUAKES_REFRESHED";
public void doRefreshEarthquakes() {
    ... Existing doRefreshEarthquakes code ... ]
    sendBroadcast(new Intent(QUAKE_REFRESHED));
}
```

# 7.2. Override the onReceive method in the EarthquakeWidget class, but be sure to call through to the superclass to ensure that the standard widget event handlers are still triggered:

```
@Override
public void onReceive(Context context, Intent intent) {
    super.onReceive(context, intent);
}
```

# 7.3. Add a check for the QUAKE_REFRESHED action you broadcast in Step 7.1, and call updateQuakes when it's received:

```
@Override
public void onReceive(Context context, Intent intent) {
    super.onReceive(context, intent);

    if (intent.getAction().equals(EarthquakeService.QUAKES_REFRESHED))
        updateQuake(context);
}
```

# 7.4. Finally, add an Intent Filter for this Intent action to the widget's manifest entry:

```
<receiver android:name="EarthquakeWidget" android:label="Last
Earthquake">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
</receiver>
```