```
```java
if (isStarted)
{
    // the activator is currently started
    // if the intent is requesting a new activator
    // stop the current activator and start
    // the new one
    if (isDifferentType(intent))
    {
        Log.d(TAG, "is differnet type");
        stopActivator();
        startDetecting(intent);
    }
    else
    {
        Log.d(TAG, "already started this type");
    }
}
else
{
    // activator not started, start it
    startDetecting(intent);
}
}

// restart in case the Service gets canceled
return START_REDELIVER_INTENT;
}
```
```

```
```java
private void startDetecting(Intent intent)
{
    activator = getRequestedActivator(intent);
    Log.d(TAG, "started: " + activator.getClass().getSimpleName());
    isStarted = true;
    activateDetectActivation();
    startForeground(NOTIFICATION_ID, getNotification()));
}
```
```

```
```java
private SpeechActivator getRequestedActivator(Intent intent)
{
    String type = intent.getStringExtra(ACTIVATION_TYPE_INTENT_KEY);
    // create based on a type name
    SpeechActivator speechActivator =
        SpeechActivatorFactory.createSpeechActivator(this, this, type);
    return speechActivator;
}
```
```

```
```java
/**
 * determine if the intent contains an activator type
 * that is different than the currently running type
 */
private boolean isDifferentType(Intent intent)
{
    boolean different = false;
```
```