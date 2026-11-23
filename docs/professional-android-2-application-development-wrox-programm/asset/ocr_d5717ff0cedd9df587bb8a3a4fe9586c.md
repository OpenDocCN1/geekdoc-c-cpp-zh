```
int freqIndex = prefs.getInt(Preferences.PREF_UPDATE_FREQ, 0);
if (freqIndex < 0)
    freqIndex = 0;

boolean autoUpdate =
    prefs.getBoolean(Preferences.PREF_AUTO_UPDATE, false);

Resources r = getResources();
int[] minMagValues = r.getIntArray(R.array.magnitude);
int[] filterValues = r.getIntArray(R.array.update_freq_values);

minimumMagnitude = minMagValues[minMagIndex];
int updateFreq = freqValues[freqIndex];

if (autoUpdate) {
    int alarmType = AlarmManager.ELAPSED_REALTIME_WAKEUP;
    long timeToRefresh = SystemClock.elapsedRealtime() +
        updateFreq*60*1000;
    alarms.setRepeating(alarmType, timeToRefresh,
        updateFreq*60*1000, alarmIntent);
}
else
    alarms.cancel(alarmIntent);

refreshEarthquakes();

return Service.START_NOT_STICKY;
}
```

+   7. In the EarthquakeLookupTask, fill in the onPostExecute stub to call stopSelf when the background refresh has completed. Because the asynchronous lookup task is called only from within onStartCommand, and only if not already running, this ensures the Service is never prematurely terminated.

```
@Override
protected void onPostExecute(Void result) {
    stopSelf();
}
```

+   8. Remove the updateTimer instance variable and the Timer Task instance doRefresh.

All code snippets in this example are part of the Chapter 9 Earthquake 4 project, available for download at Wrox.com.

# SUMMARY

Background Services are one of the most compelling reasons to develop applications on the Android platform, but using them introduces several complexities to your applications. In this chapter you learned how to use these background application components to perform processing while your applications are running in the background.