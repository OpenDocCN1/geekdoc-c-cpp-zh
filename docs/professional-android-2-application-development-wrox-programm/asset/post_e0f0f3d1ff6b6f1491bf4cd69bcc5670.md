
receiver = new EarthquakeReceiver();
registerReceiver(receiver, filter);
super.onResume();
}
```

## 4.4. Repeat the same process with the EarthquakeMap Activity.

```
NotificationManager notificationManager;

@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.earthquake_map);

    ContentResolver cr = getContentResolver();
    earthquakeCursor = cr.query(EarthquakeProvider.CONTENT_URI,
            null, null, null, null);

    MapView earthquakeMap = (MapView) findViewById(R.id.map_view);
    earthquakeMap.getOverlays().add(new
            EarthquakeOverlay(earthquakeCursor));

    String svcName = Context.NOTIFICATION_SERVICE;
    notificationManager = (NotificationManager)getSystemService(svcName);
}

@Override
public void onResume() {
    notificationManager.cancel(EarthquakeService.NOTIFICATION_ID);

    earthquakeCursor.requery();

    IntentFilter filter;
    filter = new IntentFilter(EarthquakeService.NEW_EARTHQUAKE_FOUND);
    receiver = new EarthquakeReceiver();
    registerReceiver(receiver, filter);

    super.onResume();
}

public class EarthquakeReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        notificationManager.cancel(EarthquakeService.NOTIFICATION_ID);

        earthquakeCursor.requery();

        MapView earthquakeMap = (MapView) findViewById(R.id.map_view);
        earthquakeMap.invalidate();
    }
}
```

## Advanced Notification Techniques

In the following sections you’ll learn to enhance Notifications to provide additional alerting through hardware, particularly by making the device ring, flash, and vibrate.

As each enhancement is described, you will be provided with a code snippet that can be added to the Earthquake example to provide user feedback on the severity of each earthquake as it’s detected.

> To use the Notification techniques described here without also displaying the status bar icon, simply cancel the Notification directly after triggering it. This stops the icon from displaying but doesn’t interrupt the other effects.

### Using the Defaults

The simplest and most consistent way to add sound, light, and vibration to your Notifications is to use the current user default settings. Using the defaults property you can combine:

- Notification.DEFAULT_LIGHTS
- Notification.DEFAULT_SOUND
- Notification.DEFAULT_VIBRATE

The following code snippet assigns the default sound and vibration settings to a Notification:

```
notification.defaults = Notification.DEFAULT_SOUND |
    Notification.DEFAULT_VIBRATE;
```

If you want to use all the default values you can use the Notification.DEFAULT_ALL constant.

### Making Sounds

Using an audio alert to notify the user of a device event (like incoming calls) is a technique that predates the mobile, and has stood the test of time. Most native phone events, from incoming calls to new messages and low battery, are announced by audible ringers.

Android lets you play any audio file on the phone as a Notification by assigning a location URI to the sound property, as shown in the following snippet:

```
notification.sound = ringURI;
```

To use your own custom audio, push the file onto your device, or include it as a raw resource, as described in Chapter 11.

The following snippet can be added to the announceNewQuake method within the Earthquake Service from the earlier example. It adds an audio component to the earthquake Notification, ringing the default notification ringtone if a significant earthquake (one with a magnitude greater than 6) occurs.

```
if (quake.getMagnitude() > 6) {
    Uri ringURI =
    RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION);
    newEarthquakeNotification.sound = ringURI;
}
```

### Vibrating the Phone

You can use the phone’s vibration function to execute a vibration pattern specific to your Notification. Android lets you control the pattern of a vibration; you can use vibration to convey information as well as to get the user’s attention.

To set a vibration pattern, assign an array of longs to the Notification's vibrate property. Construct the array so that values representing the length of time (in milliseconds) to vibrate alternate with values representing the length of time to pause.

Before you can use vibration in your application, you need to be granted permission. Add a uses-permission to your application to request access to the device vibration using the following code snippet:

```
<uses-permission android:name="android.permission.VIBRATE" />
```

The following example shows how to modify a Notification to vibrate in a repeating pattern of one second on and one second off, for five seconds total.

```
long[] vibrate = new long[] { 1000, 1000, 1000, 1000, 1000 };
notification.vibrate = vibrate;
```

You can take advantage of this fine-grained control to pass information to your users. In the following update to the announceNewQuake method, the phone is set to vibrate in a pattern based on the power of the quake. Earthquakes are measured on an exponential scale, so you’ll use the same scale when creating the vibration pattern.

For a barely perceptible magnitude 1 quake the phone will vibrate for a fraction of a second; for one of magnitude 10, an earthquake that would split the earth in two, your users will have a head start on the Apocalypse when their devices vibrate for a full 20 seconds. Most significant quakes fall between 3 and 7 on the Richter scale, or a more reasonable 200-millisecond-to-four-second range of vibration duration.

```
double vibrateLength = 100*Math.exp(0.53*quake.getMagnitude());
long[] vibrate = new long[] { 100, 100, (long)vibrateLength };
newEarthquakeNotification.vibrate = vibrate;
```

> The current Android Emulator does not visually or audibly indicate that the device is vibrating.

### Flashing the Lights

Notifications also include properties to configure the color and flash frequency of the device’s LED.

> Each device may have different limitations with regard to control over the LED. Where the color you specify is not available, as close an approximation as possible will be used. When using LEDs to convey information to the user keep this limitation in mind and avoid making it the only way such information is made available.

The ledARGB property can be used to set the LED’s color, while the ledOffMS and ledOnMS properties let you set the frequency and pattern of the flashing LED. You can turn the LED on by setting the ledOnMS property to 1 and the ledOffMS property to 0, or turn it off by setting both properties to 0.

Once you have configured the LED settings you must also add the FLAG_SHOW_LIGHTS flag to the Notification's flags property.

The following code snippet shows how to turn on the red device LED:

```
notification.ledARGB = Color.RED;
notification.ledOffMS = 0;
notification.ledOnMS = 1;
notification.flags = notification.flags | Notification.FLAG_SHOW_LIGHTS;
```

Controlling the color and flash frequency gives you another opportunity to pass additional information to users.

In the earthquake-monitoring example you can help your users perceive the nuances of an exponential scale by also using the device’s LED to help convey the magnitude. In the following snippet the color of the LED depends on the size of the quake, and the frequency of the flashing is inversely related to the power of the quake:

```
int color;
if (quake.getMagnitude() < 5.4)
    color = Color.GREEN;
else if (quake.getMagnitude() < 6)
    color = Color.YELLOW;
else
    color = Color.RED;

newEarthquakeNotification.ledARGB = color;
newEarthquakeNotification.ledOffMS = (int)vibrateLength;
newEarthquakeNotification.ledOnMS = (int)vibrateLength;
newEarthquakeNotification.flags = newEarthquakeNotification.flags |
Notification.FLAG_SHOW_LIGHTS;
```

> The current Android Emulator does not visually illustrate the LEDs.

### Ongoing and Insistent Notifications

You can configure Notifications as ongoing and/or insistent by setting the FLAG_INSISTENT and FLAG_ONGOING_EVENT flags.

Notifications flagged as ongoing, as in the following snippet, are used to represent events that are currently in progress (such as a download in progress or music playing in the background). An ongoing Notification is a requirement for a foreground Service, as described earlier in this chapter.

```
notification.flags = notification.flags |
Notification.FLAG_ONGOING_EVENT;
```

Ongoing events are separated from regular Notifications within the extended Notification drawer, as shown in Figure 9-6.

Insistent Notifications repeat their audio, vibration, and light settings continuously until canceled. These Notifications are typically used for events that require immediate and timely attention — such as an incoming call or the ringing of an alarm clock.
