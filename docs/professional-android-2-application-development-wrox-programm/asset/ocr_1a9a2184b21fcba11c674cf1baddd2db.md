# LISTING 10-14: Updating App Widgets based on broadcast Intents

```
public static String FORCE_WIDGET_UPDATE =
    "com.paad.chapter9.FORCE_WIDGET_UPDATE";

@Override
public void onReceive(Context context, Intent intent) {
    super.onReceive(context, intent);

    if (FORCE_WIDGET_UPDATE.equals(intent.getAction())) {
        // TODO Update widget UI.
    }
}
```

To trigger an update of your widget at any point in your application, you can broadcast an Intent using this action:

```
context.sendBroadcast(new Intent(FORCE_WIDGET_UPDATE));
```

This technique is particularly useful for reacting to system, user, or application events — like a data refresh, or a user action such as clicking buttons on the widget itself. You can also register for system event broadcasts such as changes to network connectivity, battery level, or screen brightness.

# Using Alarms

Alarms provide a middle-ground alternative to the polling and Intent-based techniques described so far.

Alarms, covered in detail in Chapter 9, provide a flexible way to schedule regular events within your application. Using alarms you can poll at regular intervals, using an Intent to trigger your updates.

Using Alarms to refresh your widgets is similar to using the Intent-driven model described earlier. Add a new Intent Filter to the manifest entry for your widget and override its onReceive method to identify the Intent that triggered it. Within your application, use the Alarm Manager to create an Alarm that fires an Intent with the registered action.

Alarms have an advantage over the minimum refresh rate, thanks to their flexibility.

Like the widgets' refresh rate, Alarms also have the ability to wake the device when they fire — making it equally important to take care to minimize battery use.

Alternatively, by using the RTC or ELAPSED_REALTIME modes when constructing your alarm, you can configure it to trigger after a minimum interval has elapsed, but only after the device has awakened:

```
alarmManager.setRepeating(AlarmManager.ELAPSED_REALTIME,
                              AlarmManager.INTERVAL_HOUR,
                              AlarmManager.INTERVAL_HOUR,
                              pi);
```