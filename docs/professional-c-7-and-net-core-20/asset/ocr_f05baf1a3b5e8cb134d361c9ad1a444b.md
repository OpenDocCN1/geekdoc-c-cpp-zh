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

The Program class to write these events is unchanged. The information from these events can now be used on using a listener and filtering only events for specific keywords, for specific log levels, or for specific tasks. You see how to create listeners later in this chapter in the “Creating Custom Listeners” section.

# Creating Event Manifest Schema

Creating a custom event source class has the advantage that you can create a manifest that describes all the trace information. Using the EventSource class without inheritance, the Settings property is set to the value EtwSelfDescribingEventFormat of the enumeration EventSourceSettings. The events are directly described by the methods invoked. When you use a class that inherits from EventSource, the Settings property has the value EtwManifestEventFormat. The event information is described by a manifest.