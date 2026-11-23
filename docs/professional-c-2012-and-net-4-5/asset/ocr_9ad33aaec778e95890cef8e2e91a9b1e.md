| EVENTLOG MEMBER | DESCRIPTION |
|---|---|
| MachineName | Specifies the system on which to read or write log entries. |
| Source | Specifies the source of the event entries to write. |
| CreateEventSource() | Creates a new event source and a new log file. |
| DeleteEventSource() | Invoke this to get rid of an event source. |
| SourceExists() | Using this element, you can verify whether the source already exists before creating an event source. |
| WriteEntry() | WriteEvent() | Write event logs with either the WriteEntry or WriteEvent method. WriteEntry is simpler, because you just need to pass a string. WriteEvent is more flexible, because you can use message files that are independent of the application and that support localization. |
| Clear() | Removes all entries from an event log. |
| Delete() | Deletes a complete event log. |

# Creating an Event Source

Before writing events, you must create an event source. You can use either the CreateEventSource method of the EventLog class or the class EventLogInstaller. Because you need administrative privileges when creating an event source, an installation program is best for defining the new source.

The following example verifies that an event log named EventLogDemoApp already exists. If it doesn’t exist, then an object of type EventSourceCreationData is instantiated that defines the source name EventLogDemoApp and the log name ProcSharpLog. Here, all events of this source are written to the ProcSharpLog event log. The default is the application log.

```
string logName = "ProCSharpLog";
string sourceName = "EventLogDemoApp";
if (!EventLog.SourceExists(sourceName))
{
    var eventSourceData = new EventSourceCreationData(sourceName, logName);
    EventLog.CreateEventSource(eventSourceData);
}
```

The name of the event source is an identifier of the application that writes the events. For the system administrator reading the log, the information helps to identify the event log entries in order to map them to application categories. Examples of names for event log sources are LoadPerf for the Performance Monitor, MSSQLSERVER for Microsoft SQL Server, msinstaller for the Windows Installer, Winlogon, Tcpip, Time-Service, and so on.

Setting the name "Application" for the event log writes event log entries to the application log. You can also create your own log by specifying a different application log name. Log files are located in the directory <windows>\System32\Winevt\Logs.

With the EventSourceCreationData class, you can also specify several more characteristics for the event log, as described in the following table.

| EVENTSOURCECREATIONDATA | DESCRIPTION |
|---|---|
| Source | Gets or sets the name of the event source. |
| LogName | Defines the log where event log entries are written. The default is the application log. |