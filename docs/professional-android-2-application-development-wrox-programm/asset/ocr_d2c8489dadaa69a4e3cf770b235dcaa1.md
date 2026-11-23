```
public void onResume() {
    earthquakeCursor.requery();

    IntentFilter filter;
    filter = new IntentFilter(EarthquakeService.NEW_EARTHQUAKE_FOUND);
    receiver = new EarthquakeReceiver();
    registerReceiver(receiver, filter);

    super.onResume();
}
```

```
@Override
public void onPause() {
    earthquakeCursor.deactivate();
    super.onPause();
}

public class EarthquakeReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        earthquakeCursor.requery();
        MapView earthquakeMap = (MapView)findViewById(R.id.map_view);
        earthquakeMap.invalidate();
    }
}
```

All code snippets in this example are part of the Chapter 9 Earthquake project, available for download at Wrox.com.

Now when the Earthquake Activity is launched it will start the Earthquake Service. This Service will then continue to run, updating the earthquake Content Provider in the background, even after the Activity is suspended or closed.

> You'll continue to upgrade and enhance the Earthquake Service throughout the chapter, first using Toasts and later using Notifications and Alarms.

At this stage the earthquake processing is done in a Service, but it's still being executed on the main GUI thread. Later in this chapter you'll learn how to tone time-consuming operations onto background threads to improve performance and avoid 'Force Close' messages.

Similarly, the Service is constantly running, taking up valuable resources. Later sections will explain how to replace the Timer with Alarms.

# Binding Activities to Services

When an Activity is bound to a Service, it maintains a reference to the Service instance itself, enabling you to make method calls on the running Service as you would on any other instantiated class.

Binding is available for Activities that would benefit from a more detailed interface with a Service. To support binding for a Service, implement the onBind method, as shown in Listing 9-5.