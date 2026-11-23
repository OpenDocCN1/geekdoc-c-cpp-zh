```
LISTING 19-11 (continued)
if (activator == null)
{
    return true;
}
else
{
    SpeechActivator possibleOther = getRequestedActivator(intent);
    different = !(possibleOther.getClass().getName().
        equals(activator.getClass().getName()));
    return different;
}

@Override
public void activated(boolean success)
{
    // make sure the activator is stopped before doing anything else
    stopActivator();

    // broadcast result
    Intent intent = new Intent(ACTIVATION_RESULT_BROADCAST_NAME);
    intent.putExtra(ACTIVATION_RESULT_INTENT_KEY, success);
    sendBroadcast(intent);

    // always stop after receive an activation
    stopSelf();
}

@Override
public void onDestroy()
{
    Log.d(TAG, "On destroy");
    super.onDestroy();
    stopActivator();
    stopForeground(true);
}

private void stopActivator()
{
    if (activator != null])
    {
        Log.d(TAG, "stopped: " + activator.getClass().getSimpleName());
        activator.stop();
        isStarted = false;
    }
}

private Notification getNotification()
{
    // determine label based on the class
    String name = SpeechActivatorFactory.getLabel(this, activator);
    String message =
```