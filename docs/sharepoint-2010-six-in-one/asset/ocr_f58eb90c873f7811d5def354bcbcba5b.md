# LISTING 17-3 (continued)

```
TwitterResult result = node.Request();
if (result.IsTwitterError)
{
    WriteEventLog("An error occurred when posting to twitter. {0}",
    result.Exception);
    return ActivityExecutionStatus.Faulting;
}
}
catch (Exception ex)
{
    WriteEventLog("An exception has occurred within the Twitter
    activity: {0} ({1})", ex.Message, ex.StackTrace);
    return ActivityExecutionStatus.Faulting;
}
return ActivityExecutionStatus.Closed;
}
#endregion Protected overridden methods
#region Private helper methods
private void WriteEventLog(string msg, params object[] args)
{
    string text = String.Format(msg, args);
    this.WriteEventLog(text);
}
private void WriteEventLog(string msg)
{
    try
    {
        if (!EventLog.SourceExists(EventLogSource))
        {
            EventLog.CreateEventSource(EventLogSource, EventLogLogName);
        }
        EventLog.WriteEntry(EventLogSource, msg);
    }
    catch (SecurityException ex)
    {
        // I know this is a bad thing to do, but where else should we log if
        we simply are not allowed to log to the event log?!
        // AKA: you're SP user needs to have access for this.
    }
}
#endregion Private helper methods
}
```