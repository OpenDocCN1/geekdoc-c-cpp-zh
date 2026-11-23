# TABLE 6-4: Relevant EventLog Event

| EVENT | DESCRIPTION |
|---|---|
| EntryWritten | Generated when an event is written to a log |

Table 6-5 describes the relevant methods of the EventLog component.

# TABLE 6-5: Relevant EventLog Methods

| METHODS | DESCRIPTION |
|---|---|
| CreateEventSource | Creates an event source in the specified log |
| DeleteEventSource | Deletes an event source and associated entries |
| WriteEntry | Writes a string to a specified log |
| Exists | Used to determine whether a specific Event Log exists |
| SourceExists | Used to determine whether a specific source exists in a log |
| GetEventLogs | Retrieves a list of all Event Logs on a particular computer |
| Delete | Deletes an entire Event Log. Use this method with care. |

Table 6-6 describes the relevant properties of the EventLog component.

# TABLE 6-6: Relevant EventLog Properties

| PROPERTIES | DESCRIPTION |
|---|---|
| Source | Specifies the source of the entry to be written |
| Log | Used to specify a log to write to. The three logs are System, Application, and Security. The Application Log is the default if not specified. |

The following example illustrates some of these methods and properties:

```
```vbnet
Sub LoggingExample()
    Dim objLog As New EventLog()
    Dim objEntryType As EventLogEntryType
    Try
        Throw (New EntryPointNotFoundException())
    Catch objEx As System.EntryPointNotFoundException
        If Not EventLog.SourceExists("Example") Then
            EventLog.CreateEventSource("Example", "System")
        End If
    End If
    objLog.Source = "Example"
    objLog.Log = "System"
    objLogEntryType = EventLogEntryType.Information
    objLog.WriteEntry("Error: " & objEx.Message, objLogEntryType)
End Try
End Sub
```
```

The preceding code declares two variables: one to instantiate your log and one to hold your entry's type information. Note that you need to check for the existence of a source prior to creating it. The following two lines of code accomplish that:

```
```vbnet
If Not EventLog.SourceExists("Example") Then
    EventLog.CreateEventSource("Example", "System")
```
```