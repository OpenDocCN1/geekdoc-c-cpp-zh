
```
notification.flags = notification.flags |
Notification.FLAG_INSISTENT;
```

## USING ALARMS

Alarms are an application-independent means of firing Intents at predetermined times and intervals.

Alarms are set outside the scope of your applications, so they can be used to trigger application events or actions even after your application has been closed. They can be particularly powerful in combination with Broadcast Receivers, enabling you to set Alarms that fire broadcast Intents, start Services, or even open Activities, without the applications’ needing to be open or running until they’re required.

As such, Alarms are an extremely effective means of reducing your application’s resource requirements, particularly when running in the background, by enabling you to stop Services and eliminate timers while maintaining the ability to perform scheduled actions.

For example, you can use Alarms to implement an alarm clock application, perform regular network lookups, or schedule time-consuming or cost-bound operations at ‘off-peak’ times.

![](img/5eb9f29342b60beb1c2227e9ed685767_353_0.png)

FIGURE 9-6

> For timing operations that occur only during the lifetime of your applications, using the Handler class in combination with Timers and Threads is a better approach than using Alarms, as this allows Android better control over system resources. Alarms provide a mechanism to reduce the lifetime of your applications by moving scheduled events out of their control.

Alarms in Android remain active while the device is in sleep mode and can optionally be set to wake the device; however, all Alarms are canceled whenever the device is rebooted.

Alarm operations are handled through the AlarmManager, a system Service accessed via getSystemService, as shown here:

```
AlarmManager alarms =
(AlarmManager)getSystemService(Context.ALARM_SERVICE);
```

To create a new one-shot Alarm, use the set method and specify an alarm type, a trigger time, and a Pending Intent to fire when the Alarm triggers. If the trigger time you specify for the Alarm occurs in the past, the Alarm will be triggered immediately.

There are four alarm types available. Your selection will determine if the time value passed in the set method represents a specific time or an elapsed wait:

- RTC_WAKEUP Wake the device from sleep to fire the Pending Intent at the clock time specified.
- RTC Fire the Pending Intent at the time specified, but do not wake the device.
- ELAPSED_REALTIME Fire the Pending Intent based on the amount of time elapsed since the device was rebooted, but do not wake the device. The elapsed time includes any period of time the device was asleep. Note that the time elapsed is calculated based on when the device was last booted.
- ELAPSED_REALTIME_WAKEUP After a specified length of time has passed since device boot, wake the device from sleep and fire the Pending Intent.

The alarm-creation process is shown in Listing 9-25.

### LISTING 9-25: Creating an Alarm

```
int alarmType = AlarmManager.ELAPSED_REALTIME_WAKEUP;
long timeOrLengthofWait = 10000;
String ALARM_ACTION = "ALARM.ACTION";
Intent intentToFire = new Intent(ALARM_ACTION);
PendingIntent pendingIntent = PendingIntent.getBroadcast(this, 0,
    intentToFire, 0);
alarms.set(alarmType, timeOrLengthofWait, pendingIntent);
```

When the Alarm goes off, the Pending Intent you specified will be broadcast. Setting a second Alarm using the same Pending Intent replaces the preexisting Alarm.

To cancel an Alarm, call cancel on the Alarm Manager, passing in the Pending Intent you no longer wish to trigger, as shown in the following snippet:

```
alarms.cancel(pendingIntent);
```

In Listing 9-26, two Alarms are set and the first one is subsequently canceled. The first is explicitly set to a specific time and will wake up the device in order to fire. The second is set to fire 30 minutes after the device is started, but will not wake the device if it's sleeping.

### LISTING 9-26: Setting and canceling an Alarm

```
AlarmManager alarms =
    (AlarmManager)getSystemService(Context.ALARM_SERVICE);
String MY_RTC_ALARM = "MY_RTC_ALARM";
String ALARM_ACTION = "MY_ELAPSED_ALARM";
PendingIntent rtcIntent =
    PendingIntent.getBroadcast(this, 0,
        new Intent(MY_RTC_ALARM), 1);
```

```
LISTING 9-26 (continued)

PendingIntent elapsedIntent =
    PendingIntent.getBroadcast(this, 0,
        new Intent(ALARM_ACTION), 1);

// Wakeup and fire intent in 5 hours.
Date t = new Date();
t.setTime(java.lang.System.currentTimeMillis() + 60*1000*5);
alarms.set(AlarmManager.RTC_WAKEUP, t.getTime(), rtcIntent);

// Fire intent in 30 mins if already awake.
alarms.set(AlarmManager.ELAPSED_REALTIME, 30*60*1000, elapsedIntent);

// Cancel the first alarm.
alarms.cancel(rtcIntent);
```

### Setting Repeating Alarms

The Alarm Manager lets you set repeating alarms for situations requiring regularly scheduled events. Repeating alarms work in exactly the same way as the one-shot alarms described earlier, but will continue to trigger at a specified interval until canceled.

Because alarms are set outside your Application context they are perfect for scheduling regular updates or data lookups so that they don’t require a Service to be constantly running in the background.

To set a repeating alarm, use the setRepeating or setInexactRepeating method on the Alarm Manager, as shown in Listing 9-27. Both support an alarm type, an initial trigger time, and a Pending Intent to fire when the alarm triggers (as described in the previous section).

Use setRepeating when you need fine-grained control over the exact interval of your repeating alarm. The interval value passed in to this method lets you specify an exact interval for your alarm, down to the millisecond.

The setInexactRepeating method is a powerful technique for reducing the battery drain associated with waking the device on a regular schedule to perform updates. Rather than specifying an exact interval, this method accepts one of the following Alarm Manager constants:

- INTERVAL_FIFTEEN_MINUTES
- INTERVAL_HALF_HOUR
- INTERVAL_HOUR
- INTERVAL_HALF_DAY
- INTERVAL_DAY

At run time Android will synchronize multiple inexact repeating alarms and trigger them simultaneously. This prevents each application from separately waking the device in a similar but non-overlapping period to perform an update or poll a network data source. By synchronizing these alarms the system is able to limit the impact of regularly repeating events on battery resources.

```
// Fire an intent exactly every hour if already awake.
alarms.setRepeating(AlarmManager.ELAPSED_REALTIME_WAKEUP,
        60*60*1000, 60*60*1000, elapsedIntent);

// Wakeup and fire an alarm about every hour
alarms.setInexactRepeating(AlarmManager.ELAPSED_REALTIME_WAKEUP,
        60*60*1000, AlarmManager.INTERVAL_DAY,
        elapsedIntent);
```

> The battery impact of setting regularly repeating alarms can be significant. It is good practice to limit your alarm frequency to the slowest acceptable rate, wake the device only if necessary, and use the inexact repeating alarm whenever possible.

### Using Repeating Alarms to Update Earthquakes

In this final modification to the Earthquake example you’ll use Alarms to replace the Timer currently used to schedule Earthquake network refreshes.

One of the most significant advantages of this approach is that it allows the Service to stop itself when it has completed a refresh, freeing significant system resources.

- 1. Start by creating a new EarthquakeAlarmReceiver class that extends BroadcastReceiver.

   ```
   package com.paad.earthquake;
   
   import android.content.BroadcastReceiver;
   import android.content.Context;
   import android.content.Intent;
   
   public class EarthquakeAlarmReceiver extends BroadcastReceiver {
   }
   ```

- 2. Override the onReceive method to explicitly start the EarthquakeService.

   ```
   @Override
   public void onReceive(Context context, Intent intent) {
       Intent startIntent = new Intent(context, EarthquakeService.class);
       context.startService(startIntent);
   }
   ```

- 3. Create a new public static String to define the action that will be used to trigger the Broadcast Receiver.

   ```
   public static final String ACTION_REFRESH_EARTHQUAKE_ALARM =
           "com.paad.earthquake.ACTION_REFRESH_EARTHQUAKE_ALARM";
   ```

- 4. Add the new EarthquakeAlarmReceiver to the manifest, including an <intent-filter> tag that listens for the action defined in Step 3.
