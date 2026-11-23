Within this key, the value EventMessageFile is configured to point to a resource DLL that holds error messages:

+   - Event ID — The event identifier specifies a particular event message.
+   - Category — A category can be defined so that event logs can be filtered when using the Event Viewer.
+   - Categories can be defined according to an event source.

# Event-Logging Classes

For writing event logs, two different Windows APIs exist. One API, available since Windows Vista, is wrapped by the classes in the namespace System.Diagnostics.Eventing. The other wrapper classes are in the System.Diagnostics namespace.

> NOTE This book covers event logging using the System.Diagnostics namespace. The other event logs from the System.Diagnostics.Eventing namespace don't have strong support for .NET, require several command-line tools, and unsafe C# code. If you want to use System.Diagnostics.Eventing, you can find a procedure at http://weblogs.thinktecture.com/cnagel to do so.

The System.Diagnostics namespace has the following classes for event logging.

| CLASS | DESCRIPTION |
|---|---|
| EventLog | With the EventLog class, you can read and write entries in the event log, and establish applications as event sources. |
| EventLogEntry | The EventLogEntry class represents a single entry in the event log. With the EventLogEntryCollection class, you can iterate through EventLogEntry items. |
| EventLogInstaller | The EventLogInstaller class is the installer for an EventLog component. EventLogInstaller calls EventLog.CreateEventSource to create an event source. |
| EventLogTraceListener | With the help of the EventLogTraceListener, traces can be written to the event log. This class implements the abstract class TraceListener. |

The heart of event logging is in the EventLog class. The members of this class are explained in the following table.

> NOTE Chapter 18, “Deployment,” explains how to create installation programs.

| EVENTLOG MEMBER | DESCRIPTION |
|---|---|
| Entries | With the Entries property, you can read event logs. Entries returns an EventLogEntryCollection that contains EventLogEntry objects holding information about the events. There is no need to invoke a Read method. The collection is filled as soon as you access this property. |
| Log | Specifies the log for reading or writing event logs. |
| LogDisplayName | A read-only property that returns the display name of the log. |