SpecialFolder enumeration value ProgramFiles. If you need to share the messages file among multiple applications, you can put it into Environment.SpecialFolder.CommonProgramFiles.

If the file exists, a new object of type EventSourceCreationData is instantiated. In the constructor, the name of the source and the name of the log are defined. You use the properties CategoryResourceFile, MessageResourceFile, and ParameterResourceFile to define a reference to the resource file. After the event source is created, you can find the information on the resource files in the registry with the event source. The method CreateEventSource registers the new event source and log file. Finally, the method RegisterDisplayName from the EventLog class specifies the name of the log as it is displayed in the Event Viewer. The ID 5001 is taken from the message file (code file EventLogDemo/Program.cs):

```
string logName = "ProcSharpLog";
string sourceName = "EventLogDemoApp";
string resourceFile = Environment.GetFolderPath(
    Environment.SpecialFolder.ProgramFiles) +
    @"\ProcSharp\EventLogDemoMessages.dll";

if (!EventLog.SourceExists(sourceName))
{
    if (!File.Exists(resourceFile))
    {
        Console.WriteLine("Message resource file does not exist");
        return;
    }

    var eventSource = new EventSourceCreationData(sourceName, logName);
    eventSource.CategoryResourceFile = resourceFile;
    eventSource.CategoryCount = 4;
    eventSource.MessageResourceFile = resourceFile;
    eventSource.ParameterResourceFile = resourceFile;

    EventLog.CreateEventSource(eventSource);
}
else
{
    logName = EventLog.LogNameFromSourceName(sourceName, ".");
}

var evLog = new EventLog(logName, ".", sourceName);
evLog.RegisterDisplayName(resourceFile, 5001);
```

> NOTE To delete a previously created event source, you can use EventLog.DeleteEventSource(sourceName). To delete a log, you can invoke EventLog.Delete(logName).

Now you can use the WriteEvent method instead of WriteEntry to write the event log entry. WriteEvent requires an object of type EventInstance as a parameter. With the EventInstance, you can assign the message ID, the category, and the severity of type EventLogEntryType. In addition to the EventInstance parameter, WriteEvent accepts parameters for messages that have parameters and binary data in the form of a byte array.

```
using (var log = new EventLog(logName, ".", sourceName))
{
    var info1 = new EventInstance(1000, 4,
        EventLogEntryType.Information);
```