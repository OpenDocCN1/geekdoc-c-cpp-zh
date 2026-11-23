

If the details available in the standard extended view are insufficient (or unsuitable) for your Notification, you can create your own layout and assign it to your Notification using a Remote View. Figure 9-5 shows the custom layout defined, assigned, and modified in Listings 9-21, 9-22, and 9-23, respectively.

![](img/5eb9f29342b60beb1c2227e9ed685767_345_0.png)

### LISTING 9-21: Creating a custom layout for the Notification status window

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:padding="5dp"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent" >
    <ImageView
        android:id="@+id/status_icon"
        android:layout_width="wrap_content"
        android:layout_height="fill_parent"
        android:layout_alignParentLeft="true" 
    />
    <RelativeLayout
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:paddingLeft="10px"
        android:layout_toRightOf="@id/status_icon">
        <TextView
            android:id="@+id/status_text"
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:layout_alignParentTop="true"
            android:text="@string/ongoing"
            android:textSize="14sp"
            android:textStyle="bold"
        />
        <ProgressBar
            android:id="@+id/status_progress"
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:layout_below="@id/status_text"
            android:progressDrawable="@android:drawable/progress_horizontal"
            android:indeterminate="false"
            android:indeterminateOnly="false"
        />
    </RelativeLayout>
</RelativeLayout>
```

To assign your custom layout to the Notification, create a new RemoteView object and assign it to the contentView property. You will also need to assign a PendingIntent to the contentIntent property, as shown in Listing 9-22, in which a custom content View is assigned to an ongoing Notification.

### LISTING 9-22: Applying a custom layout to the Notification status window

```java
Notification notification = new Notification(R.drawable.icon,
    "Custom Content",
    System.currentTimeMillis());
notification.flags = notification.flags | Notification.FLAG_ONGOING_EVENT;
notification.contentView = new RemoteViews(this.getPackageName(),
    R.layout.my_status_window_layout);
Intent intent = new Intent(this, MyActivity.class);
PendingIntent pendingIntent = PendingIntent.getActivity(this, 0, intent, 0);
notification.contentIntent = pendingIntent;
```

> Note that when you manually set the contentView property you must also set the contentIntent or an exception will be thrown when the notification is triggered.
>
> Remote Views are a mechanism that enables you to embed and control a layout embedded within a separate application, most commonly when creating home screen widgets. There are strict limits on the Views you can use when creating a layout to be used for a Remote View. These are covered in some detail in the next chapter.

To modify the properties and appearance of the Views used in your status window layout, use the set* methods on the Remote View object, as shown in Listing 9-23, which modifies each of the Views used in the layout defined in Listing 9-21.

### LISTING 9-23: Customizing your extended notification window layout

```java
notification.contentView.setImageViewResource(R.id.status_icon,
    R.drawable.icon);
notification.contentView.setTextViewText(R.id.status_text,
    "Current Progress");
notification.contentView.setProgressBar(R.id.status_progress,
    100, 50, false);
```

This technique is particularly useful when used with ongoing events (such as in progress downloads or playing media) to convey details on progress. You'll learn more about ongoing Notifications later in this chapter.

## Triggering Notifications

To fire a Notification, pass it in to the notify method on the NotificationManager along with an integer reference ID, as shown in Listing 9-24.

### LISTING 9-24: Triggering a Notification

```java
int notificationRef = 1;
notificationManager.notify(notificationRef, notification);
```

To update a Notification that's already been fired, re-trigger it using the Notification Manager, passing the notify method the same reference ID. You can pass in either the same Notification object or an entirely new one. As long as the ID values are the same, the new Notification will be used to replace the status icon and extended status window details.

You also use the reference ID to cancel Notifications by calling the cancel method on the Notification Manager, as shown here:

```java
notificationManager.cancel(notificationRef);
```

Canceling a Notification removes its status bar icon and clears it from the extended status window.

## Adding Notifications and Toasts to the Earthquake Monitor

In the following example, the EarthquakeService is enhanced to trigger a Notification for each new earthquake. As well as displaying a status bar icon, the expanded Notification view will display the magnitude and location of the latest quake, and selecting it will open the Earthquake Activity.

- 1. Within the EarthquakeService, start by creating a new Notification instance variable to store the Notification object used to control the status bar icon and extended status window item details.

    private Notification newEarthquakeNotification;
    public static final int NOTIFICATION_ID = 1;

- 2. Extend the onCreate method to create this Notification object.

    @Override
    public void onCreate() {
        updateTimer = new Timer("earthquakeUpdates");
    
        int icon = R.drawable.icon;
        String tickerText = "New Earthquake Detected";
        long when = System.currentTimeMillis();
    
        newEarthquakeNotification = new Notification(icon,
                                                   tickerText,
                                                   when);
    }

- 3. Now return to the EarthquakeLookupTask implementation. Expand the onProgressUpdate stub to trigger the Notification after each new earthquake is added to the Content Provider. Before initiating the Notification, update the extended details using setLatestEventInfo. Also create and display a new Toast to announce each new quake.

    @Override
    protected void onProgressUpdate(Quake... values) {
        String svcName = Context.NOTIFICATION_SERVICE;
        NotificationManager notificationManager =
            (NotificationManager)getSystemService(svcName);
        Context context = getApplicationContext();
        String expandedText = values[0].getDate().toString();
        String expandedTitle = "M: " + values[0].getMagnitude() + " " + values[0].getDetails();
        Intent startActivityIntent = new Intent(EarthquakeService.this,
        Earthquake.class);
        PendingIntent launchIntent =
        PendingIntent.getActivity(context, 0, startActivityIntent, 0);
        newEarthquakeNotification.setLatestEventInfo(context,
        expandedTitle,
        expandedText,
        launchIntent);
        newEarthquakeNotification.when =
        java.lang.System.currentTimeMillis();
        notificationManager.notify(NOTIFICATION_ID,
        newEarthquakeNotification);
        Toast.makeText(context, expandedTitle, Toast.LENGTH_SHORT).show();
    }

- 4. The final step is to clear and disable Notifications within the two Activity classes. This is done to dismiss the status icon when the application is active.

- 4.1. Starting with the Earthquake Activity, modify the onCreate method to get a reference to the Notification Manager.

    NotificationManager notificationManager;
    @Override
    public void onCreate(Bundle savedInstanceState) {
        ...
        String svcName = Context.NOTIFICATION_SERVICE;
        notificationManager =
        (NotificationManager)getSystemService(svcName);
    }

- 4.2. Modify the onReceive method of the EarthquakeReceiver. As this is registered only (so it will execute only) when the Activity is active, you can safely cancel all earthquake notifications here as soon as they're triggered.

    @Override
    public void onReceive(Context context, Intent intent) {
        loadQuakesFromProvider();
        notificationManager.cancel(EarthquakeService.NOTIFICATION_ID);
    }

- 4.3. Next, extend the onResume method to cancel the Notification when the Activity becomes active.

    @Override
    public void onResume() {
        notificationManager.cancel(EarthquakeService.NOTIFICATION_ID);
    }
    IntentFilter filter;
    filter = new IntentFilter(EarthquakeService.NEW_EARTHQUAKE_FOUND);

