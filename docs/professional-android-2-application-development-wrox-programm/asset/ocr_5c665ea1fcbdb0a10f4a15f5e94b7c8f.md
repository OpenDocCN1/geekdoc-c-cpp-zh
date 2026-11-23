```
LISTING 5-19 (continued)
if (type.equals("alien")) {
    Intent startIntent = new Intent(BURN, data);
    startIntent.putExtra("latitude", lat);
    startIntent.putExtra("longitude", lng);
    context.startActivity(startIntent);
}
}
```

# Registering Broadcast Receivers in Your Application Manifest

To include a Broadcast Receiver in the application manifest, add a <receiver> tag within the application node, specifying the class name of the Broadcast Receiver to register. The receiver node needs to include an intent-filter tag that specifies the action string being listened for, as shown in Listing 5-20.

```
LISTING 5-20: Registering a Broadcast Receiver in XML
<receiver android:name=".LifeformDetectedBroadcastReceiver">
    <intent-filter>
        <action android:name="com.paad.action.NEW_LIFEFORM"/>
    </intent-filter>
</receiver>
```

Broadcast Receivers registered this way are always active, and will receive broadcast Intents even when the application has been killed or hasn’t been started.

# Registering Broadcast Receivers in Code

You can also register Broadcast Receivers in code. A receiver registered programmatically will respond to broadcast Intents only when the application component it is registered within is running.

This is typically useful when the Receiver is being used to update UI elements in an Activity. In this case it’s good practice to un-register the Broadcast Receiver when the Activity isn’t visible (or active).

Listing 5-21 shows how to register a Broadcast Receiver in code using the IntentFilter class.

```
LISTING 5-21: Registering a Broadcast Receiver in code
// Create and register the broadcast receiver.
IntentFilter filter = new IntentFilter(NEW_LIFEFORM_DETECTED);
LifeformDetectedBroadcastReceiver r = new LifeformDetectedBroadcastReceiver();
registerReceiver(r, filter);
```

To un-register a Broadcast Receiver use the unregisterReceiver method on your application context, passing in a Broadcast Receiver instance as follows:

```
unregisterReceiver(receiver);
```