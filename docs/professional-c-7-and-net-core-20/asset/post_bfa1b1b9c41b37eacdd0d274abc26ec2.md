
<EventID></EventID>
<Version>0</Version>
<Level>4</Level>
<Task>0</Task>
<Opcode>0</Opcode>
<Keywords>0x</Keywords>
<TimeCreated SystemTime="2012-12-27T10:42:07.963030900+00:50" />
<Correlation ActivityID="{00000000-0000-0000-0000-000000000000}" />
<Execution ProcessID="12700" ThreadID="19340" ProcessorID="1" />
<Channel Name="30" UserTime="15" />
<Computer /></Computer></System>
<UserData>
<System>
<EventData>
<Data Name="Info">started app</Data>
<EventData>
<dataName Culture="en-US">
<TaskStartup></Task>
<RenderingInfo>
</Event>

The error information is shown with the trace as shown here:

```
<EventData>
<Data Name="Message">An error occurred while sending the request.</Data>
<Data Name="Result">-2146233088</Data>
</EventData>
```

## PerfView

Another tool to read trace information is PerfView. You can download this tool from the Microsoft downloads page https://www.microsoft.com/download/details.aspx?id=28567. Version 1.9 of this tool has great enhancements for using it with Visual Studio and the self-describing ETW format from EventSource. This tool doesn't need to be installed; just copy the tool where you need it. After you start this tool, it makes use of the subdirectories where it is located and allows directly opening the binary ETL file. Figure 29-19 shows PerfView opening the file mytrace.etl created by logman.

![](img/f39ef1cbdb002552be11a83e02969baf_970_0.png)

FIGURE 29-1

## Deriving from EventSource

Instead of directly using an instance of EventSource, all the information that could be traced can be defined in a single place. For many applications, it's enough to define just one event source. This event source can be defined in a separate logging assembly. The event source class needs to derive from the base class EventSource. With this custom class, all the trace information that should be written can be defined by separate methods that invoke the WriteEvent method of the base class. The class is implemented with the Singleton pattern, which offers a static Log property that returns an instance. Naming this property Log is a convention used with event sources. The private constructor calls the constructor of the base class to set the event source name (code file EventSourceSampleInheritance/SampleEventSource.cs):

```
public class SampleEventSource : EventSource
{
    private SampleEventSource()
        : Base("Wrox-SampleEventSource2*" ) { }

    public static SampleEventSource Log = new SampleEventSource();

    public void Startup() => WriteEvent(1);

    public void CallService(string url) => WriteEvent(2, url);

    public void CalledService(string url, int length) =>
        WriteEvent(3, url, length);

    public void ServiceError(string message, int error) =>
        WriteEvent(4, message, error);
}
```

All the void methods of an event source class are used to write event information. In case you're defining a helper method, it needs to be annotated with the NonEvent attribute.

In a simple scenario where only information messages should be written, nothing more is necessary. Besides passing an event ID to the trace log, the WriteEvent method has 18 overloads that allow passing message strings, int, and long values, and any number of objects.

With this implementation, you can use the members of the SampleEventSource type to write trace messages as shown in the Program class. The Main method makes a trace log calling the Startup method, invokes the NetworkRequestSample method to create a trace log via the CallService method, and makes a trace log in case of an error (code file EventSourceSampleInheritance/Program.cs):

```
public class Program
{
    static async Task Main()
    {
        SampleEventSource.Log.Startup();
        Console.WriteLine("* Log Guid: {SampleEventSource.Log.Guid}");
        Console.WriteLine("* Name: {SampleEventSource.Log.Name}");
        await NetworkRequestSampleAsync();
        Console.ReadLine();
    }
}
```

```
private static async Task NetworkRequestSampleAsync()
{
    try
    {
        var client = new HttpClient();
        var url = "http://www.cinnovation.com";
        SampleEventSource.Log.CallService(url);
        string result = await client.GetStringAsync(url);
        SampleEventSource.Log.CalledService(url, result.Length);
        Console.WriteLine("Complete.....................");
    }
    catch (Exception ex)
{
    SampleEventSource.Log.ServiceError(ex.Message, ex.HResult);
    Console.WriteLine(ex.Message);
}
}
```

When you run the app with these commands with a developer command prompt from the directory of the project, you produce an XML file that contains information about the traces:

- > logman start mysession -p "{1cede2a-4250-5660-1ff0-f718bbea5138}"
- -o log2.etl -ets
- > dotnet run
- > logman stop mysession -ets
- > tracerpt log2.etl -o log.xml -of XML

The event information about the service call is shown here:

```
<Event xmlns="http://schemas.microsoft.com/win/2004/08/events/event">
  <System>
    <Provider Name="MyCompany.SampleEventSource"/>
    <EventID>1</EventID>
    <Version>0</Version>
    <Level>4</Level>
    <Task>0</Task>
    <Opcode>0</Opcode>
    <Keywords>0xF000000000000000</Keywords>
    <TimeCreated SystemTime="2017-12-23T13:32:00.015066500+00:59" />
    <Correlation ActivityID="{00000000-0000-0000-0000-000000000000}" />
    <Execution ProcessID="6196" ThreadID="36392" ProcessorID="0" />
    <Channel />
    <Computer /></Computer></System>
  <EventData>
    <Data Name="url">http://www.cninnovation.com</Data>
  </EventData>
  <RenderingInfo Culture="en-US">
    <Task>CallService/Task</Task>
  </RenderingInfo>
</Event>
```

## Using Annotations with EventSource

Creating an event source class that derives from EventSource, you have more control on defining the trace information. You can add annotations to the methods by using attributes.

By default, the name of the event source is the same as the name of the class, but you can change the name and the unique identifier by applying the EventSource attribute. Every event trace method can be accompanied by the Event attribute. Here you can define the ID of the event, an opcode, the trace level, custom keywords, and tasks. This information is used to create manifest information for Windows to define what information is logged. The base methods WriteEvent that are called within the methods using EventSource need to match the event ID defined by the Event attribute, and the variable names passed to the WriteEvent methods need to match the argument names of the declared method.

With the sample class SampleEventSource, custom keywords are defined by the inner class Keywords. The members of this class are cast to the enumeration type EventKeywords. EventKeywords is a flag-based enum of type long that defines only values with upper bits starting with bit 42. You can use all the lower bits to define custom keywords. The Keywords class defines values for the lowest four bits set to Network, Database, Diagnostics, and Performance. The enum EventTask is a similar flags-based enumeration.

Contrary to EventKeywords, an int is enough for its backing store, and EventTask doesn't have predefined values (only the enumeration value None = 0 is predefined). Like the Keywords class, the Task class defines custom tasks for the EventTask enumeration (code file EventSourceSampleAnnotations/SampleEventSource.cs):

```
class SampleEventSource : EventSource
{
    public class Keywords
    {
        public const EventKeywords Network = (EventKeywords)1;
        public const EventKeywords Database = (EventKeywords)2;
        public const EventKeywords Diagnostics = (EventKeywords)4;
        public const EventKeywords Performance = (EventKeywords)8;
    }

    public class Tasks
    {
        public const EventTask CreateMenus = (EventTask)1;
        public const EventTask QueryMenus = (EventTask)2;
    }

    private SampleEventSource()
    {
    }

    public static SampleEventSource Log = new SampleEventSource();

    [Event(1, Opcode = EventOpcode.Start, Level = EventLevel.Verbose)]
    public void opcodeStart() => WriteEvent(1);

    [Event(2, Opcode = EventOpcode.Info, Keywords = Keywords.Keywords.Network,
        Level = EventLevel.Verbose, Message = "{0}")]
    public void callService(string url) => WriteEvent(2, url);

    [Event(3, Opcode = EventOpcode.Info, Keywords = Keywords.Keywords.Network,
        Level = EventLevel.Verbose, Message = "{0}", length = (1)*)]
    public void calledService(string url, int length)
    {
        WriteEvent(3, url, length);
    }

    [Event(4, Opcode = EventOpcode.Info, Keywords = Keywords.Keywords.Network,
        Level = EventLevel.Error, Message = "{0} error: {1}")]
    public void serviceError(string message, int error) =>
        WriteEvent(4, message, error);

    [Event(5, Opcode = EventOpcode.Info, Task = Tasks.TaskCreateMenus,
        Level = EventLevel.Verbose, Keywords = Keywords.Keywords.Network)]
    public void SomeMain() => WriteEvent(5);
}
```

The Program class to write these events is unchanged. The information from these events can now be used by using a listener and filtering only events for specific keywords, for specific log levels, or for specific tasks. You see how to create listeners later in this chapter in the “Creating Custom Listeners” section.

## Creating Event Manifest Schema

Creating a custom event source class has the advantage that you can create a manifest that describes all the trace information. Using the EventSource class without inheritance, the Settings property is set to the value EtwSelfDescribingEventFormat of the enumeration EventSourceSettings. The events are directly described by the methods invoked. When you use a class that inherits from EventSource, the Settings property has the value EtwManifestEventFormat. The event information is described by a manifest.
