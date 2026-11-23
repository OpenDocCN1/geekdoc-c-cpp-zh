To assign a completed configuration Activity to a widget you must add it to the widget settings file using the configure tag. The activity must be specified by its fully qualified package name, as shown here:

```
<?xml version="1.0" encoding="utf-8"?>
<appwidget-provider
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:initialLayout="@layout/my_widget_layout"
    android:minWidth="146dp"
    android:minHeight="146dp"
    android:label="My App Widget"
    android:updatePeriodMillis="3600000"
    android:configure="com.paad.chapter9.MyWidgetConfigurationActivity"
/>

```

# CREATING AN EARTHQUAKE WIDGET

The following instructions show you how to create a new home-screen widget to display details for the latest earthquake detected. The UI for this widget is simple to the point of being inane; this is a side effect of keeping the example as concise as possible. Note that it does not conform to the widget style guidelines.

Once completed and added to the home screen, your widget will appear as in Figure 10-2.

Using a combination of the update techniques described above, this widget listens for broadcast Intents that announce an update has been performed and sets the minimum update rate to ensure it is updated once per day regardless.

The following code extends the Earthquake application last seen in Chapter 8:

+   1. Start by creating the layout for the widget UI as an XML resource. Use a Linear Layout to configure Text Views that display the quake magnitude and location:

```
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:background="@PPI"
    android:padding="5sp">
<TextView
    android:id="@+id/widget_magnitude"
    android:layout_width="wrap_content"

```

![](bbox=[0.62, 0.33, 0.93, 0.69])

FIGURE 10-2