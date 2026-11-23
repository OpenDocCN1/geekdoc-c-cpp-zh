# Handler Methods

When the service is stopped, the OnStop method is called. You should stop the service functionality in this method:

```
protected override void OnStop()
{
    quoteServer.Stop();
}
```

In addition to OnStart and OnStop, you can override the following handlers in the service class:

+   - OnPause—Called when the service should be paused.
+   - OnContinue—Called when the service should return to normal operation after being paused. To make it possible for the overridden methods OnPause and OnContinue to be called, the CanPauseAndContinue property must be set to true.
+   - OnShutdown—Called when Windows is undergoing system shutdown. Normally, the behavior of this method should be similar to the OnStop implementation; if more time is needed for a shutdown, you can request more. Similarly to OnPause and OnContinue, a property must be set to enable this behavior: CanShutdown must be set to true.
+   - OnPowerEvent—Called when the power status of the system changes. Information about the change of the power status is in the argument of type PowerBroadcastStatus. PowerBroadcastStatus is an enumeration with values such as Battery Low and PowerStatusChange. Here, you will also get information if the system would like to suspend (querySuspend), which you can approve or deny. You can read more about this later in this chapter.
+   - OnCustomCommand—This is a handler for custom commands sent by a service control program.

The method signature of OnCustomCommand has an int argument where you retrieve the custom command number. The value can be anything from 128 to 256; values below 128 are system-reserved values. In your service, you are reading the quotes file with the custom command 128:

```
protected override void OnPause()
{
    quotesServer.Suspend();
}
```

```
protected override void OnContinue()
{
    quotesServer.Resume();
}
```

```
public const int commandRefresh = 128;
protected override void OnCustomCommand(int command)
{
    switch (command)
    {
        case commandRefresh:
            quoteServer.RefreshQuotes();
            break;
        default:
            break;
    }
}
```