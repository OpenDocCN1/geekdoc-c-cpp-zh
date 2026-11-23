
## Tracking Device Movement

## WHAT'S IN THIS CHAPTER?

- Using the Android location service to continuously track device location
- Using the Google Maps library to plot location data on a map
- Using broadcast receivers to track location in the background
- Considering effects on battery life

As an introduction to the Android location service, Chapter 2 discussed how to get the current location of a device. This chapter showcases additional functionality and presents an example app that tracks the location of a device as it moves. The app built in this chapter demonstrates how to receive the device’s current location, persist that location in a database, and plot the path traveled — all the persisted locations — on a map using the Google Maps external library for Android.

With the additional functionality comes additional complexity. Continuously tracking device location data implies keeping more device hardware (such as Wi-Fi radio or GPS radio) active, which can adversely affect battery life. Also, the app needs to handle cases where it receives incorrect location data, as well as cases where one or all of the location providers are not available.

The example app for this chapter consists of three Android application components: an activity to display both the current location and previous locations, a broadcast receiver that receives location data in the background and stores the new locations in a database, and another broadcast receiver that receives location updates only when the app is in the foreground in order to update the display.

The main screen of the app looks like Figure 3-1.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_63_0.png)

FIGURE 3-1: Main screen for the example app showing the map and the start and stop buttons

## COLLECTING LOCATION DATA

One of the tasks that the example app needs to perform is the collection and persistence of location data. Additionally, the app should continue to collect and save location data even when not in the foreground. The app should not stop tracking location data simply because the user receives a phone call or decides to respond to an e-mail.

Two of the Android application components that can be used to perform background tasks are services and broadcast receivers. Each one has a unique list of pros and cons for tracking location data. The decision of which one to use will be heavily based on the needs of the app.

This chapter's example app uses a broadcast receiver to receive location updates in the background. However, this chapter also provides the shell of a service for receiving the location updates in the background, and provides some guidance for determining when to use a broadcast receiver and when to use a service.

## Receiving Location Updates with a Broadcast Receiver

Using a broadcast receiver to acquire location information is similar to using a broadcast receiver to receive notification of other Android events. A receiver is passed intents based on a filter, and those intents contain data for the broadcast receiver to read and process.

To receive location updates with a broadcast receiver, a developer must, in no particular order:

- Create a class that extends BroadcastReceiver.
- Register the child class as a BroadcastReceiver with Android.
- Register an intent to be broadcast when Android receives new location information with the LocationManager.

The following sections tackle these three musts.

### Extending BroadcastReceiver

As stated earlier, the example app uses two broadcast receivers to track and display device location. Because these two classes will share some common functionality, both broadcast receivers extend LocationBroadcastReceiver. LocationBroadcastReceiver contains the functionality for retrieving location data from an intent and passing it along to its children.

The intent that is passed to LocationBroadcastReceiver can contain more than just the updated location information. Recall from Chapter 2 that the LocationListener interface provides methods that not only allow the Android location service to send location updates, but to also send messages to a LocationListener about the status of location providers as well as when location providers are enabled or disabled. The same information can be retrieved from the intent that is passed to a broadcast receiver. Table 3-1 lists the extras that can reside in an intent's extras bundle when the intent is sent from the Android location service.

### TABLE 3-1: Intent Extra Constants

| CONSTANT | DATA TYPE | PROVIDED DATA |
| :--- | :--- | :--- |
| LocationManager.KEY_LOCATION_CHANGED | Location | Updated location information |
| LocationManager.KEY_PROVIDER_ENABLED | boolean | Flag for broadcast event when a provider is enabled/disabled |
| LocationManager.KEY_PROXIMITY_ENTERING | boolean | Indicates when a proximity alert is entering or exiting |
| LocationManager.KEY_STATUS_CHANGED | int | The updated status of a location provider when the change in status is broadcast |

Querying the intent extras for the values presented in Table 3-1 provides the reasons why the intent was broadcast. For example, if LocationManager.KEY_LOCATION_CHANGED exists in the extras, the intent was sent in response to a new device location becoming available.

### LISTING 3-4: Reading a location intent

```
@Override
public void onReceive(Context context, Intent intent)
{
    if (intent.hasExtra(LocationManager.KEY_LOCATION_CHANGED))
    {
        // ...
    }
    else if (intent.hasExtra(LocationManager.KEY_PROVIDER_ENABLED))
    {
        // ...
    }
    else if (intent.hasExtra(LocationManager.KEY_PROXIMITY_ENTERING))
    {
        // ...
    }
    else if (intent.hasExtra(LocationManager.KEY_STATUS_CHANGED))
    {
        // ...
    }
}
```

### Registering the BroadcastReceiver with Android

To have a broadcast receiver receive intents that were broadcast, it needs to be registered with Android. There are two ways to perform the registration: in the manifest for your app or by calling registerReceiver() on a Context. Although each registration method will ultimately achieve the same result, they cause Android to interact differently with a broadcast receiver.

### Manifest Registration

The manifest registration method allows a broadcast receiver to receive intents as they become available even if no other application components are currently running. With location intents, this means after the LocationManager has been made aware of the desire to receive location information via a call to LocationManager.requestLocationUpdates(). Manifest registration provides an easy method to have an app be notified of location updates in the background, which is one of the requirements of this chapter's example app.

The broadcast receiver that will receive location updates in the background for the example app is TrackLocationBroadcastReceiver. To register the broadcast receiver in the application manifest, a <receiver> element must be placed in the <application> section of the AndroidManifest.xml. Though only the name of the class that extends BroadcastReceiver needs to be specified, it makes sense to also specify the filter in the manifest as well so the broadcast receiver will only receive intents relevant to the app. The application manifest declaration for the broadcast receiver that tracks location updates is presented in Listing 3-2.

### LISTING 3-2: Broadcast receiver manifest declaration

```
<receiver android:name=".location.TrackLocationBroadcastReceiver">
    <intent-filter >
        <action android:name="root.gast.playground.location.ACTION_LOCATION_CHANGED"/>
    </intent-filter>
</receiver>
```

In Listing 3-2, the android:name attribute for the receiver is used to declare which class is the broadcast receiver that should receive the location updates. The code also specifies that intents with the action "root.gast.playground.location.ACTION_LOCATION_CHANGED" should be sent to the receiver by declaring an action in the intent filter element.

The name of the action that is specified is unique to this app. The string declared as the name in the manifest will match a string that is used to set up the intent that will be broadcast for location updates.

Registering broadcast receivers in the manifest enables you to “hook in” your broadcast receiver to Android in order to receive intents without needing to do anything with the broadcast receiver in your code. If you scan the example app for references to TrackLocationBroadcastReceiver, you won’t find any. The code does not even need to instantiate a TrackLocationBroadcastReceiver instance because Android will take care of creating the instance and managing its life cycle. TrackLocationBroadcastReceiver automatically starts receiving location updates when a pending intent is registered with the LocationManager (and location updates are provided from a location provider) and stops receiving updates when the pending intent is unregistered from the LocationManager. In the example app, the pending intent is registered when the user presses the Start Tracking button and is unregistered when the user presses the Stop Tracking button in the main activity.

One important point to keep in mind when using manifest-registered broadcast receivers is that the actual instance that receives the call to onReceive() is valid only for the duration of the onReceive() call. In fact, each call to onReceive() may be on a different instance of the broadcast receiver. This means that you should avoid making asynchronous calls to other classes, or storing class-level state that may be needed for subsequent calls to onReceive().

### Manual BroadcastReceiver Registration

To register a broadcast receiver outside the application manifest, an app needs to call registerReceiver() on a Context instance. This should be done in application components that have life cycle methods for both starting and stopping a component (such as services and activities) because the broadcast receiver also needs to be unregistered with a call to unregisterReceiver(). Failure to reregister a broadcast receiver in an activity results in an exception where Android warns about a memory leak. This is one of the differences between manifest-based registration and manual registration. When using manual registration, the app is responsible for the life cycle of the broadcast receiver, whereas in manifest-based registration, Android takes care of the life cycle.

The other, more significant difference between manifest-based registration and manual registration is that manual registration causes Android to use the same broadcast receiver instance. For manifestly registered broadcast receivers, this means an app can store class-level state to be used for subsequent calls to onReceive().

The example app uses a manually registered broadcast receiver to update the display with new location data as it arrives. TrackLocationActivity is responsible for maintaining the state of the display and ensuring new locations are added to the map. Because TrackLocationActivity needs to be made aware of location updates, it contains an inner class broadcast receiver that will receive location updates.
