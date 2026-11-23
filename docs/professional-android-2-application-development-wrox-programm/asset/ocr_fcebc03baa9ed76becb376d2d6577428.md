```
// Add the new quake to our list of earthquakes.
earthquakes.add(_quake);

// Notify the array adapter of a change.
aa.notifyDataSetChanged();
)
```

# 8. Modify your onCreate method to call refreshEarthquakes on startup:

```
@Override
public void onCreate(Bundle icicle) {
    super.onCreate(icicle);
    setContentView(R.layout.main);

    earthquakeListView = (ListView)this.findViewById(R.id.earthquakeListView);
    int layoutID = android.R.layout.simple_list_item_1;
    aa = new ArrayAdapter<Quake>(this, layoutID , earthquakes);
    earthquakeListView.setAdapter(aa);

    refreshEarthquakes();
)
```

> The Internet lookup is currently happening on the main UI thread. This is bad form, as the application will become unresponsive if the lookup takes longer than a few seconds. In Chapter 9 you'll learn how to move expensive or time-consuming operations like this into a Service and onto a background thread.

+   9. If you run your project, you should see a List View that features the earthquakes from the last 24 hours with a magnitude greater than 2.5, as shown in the screen shot in Figure 5-6.

+   10. There are two more steps needed to make this a more useful application. First, create a new Menu Item to let users refresh the earthquake feed on demand.

+   10.1. Start by adding a new external string for the menu option:

```
<string name="menu_update">
Refresh Earthquakes
</string>
```

+   10.2. Then override the Activity’s onCreate Options Menu and onOptionsItem Selected methods to display and handle the Refresh Earthquakes Menu Item:

![](bbox=[0.625, 0.55, 0.934, 0.921])