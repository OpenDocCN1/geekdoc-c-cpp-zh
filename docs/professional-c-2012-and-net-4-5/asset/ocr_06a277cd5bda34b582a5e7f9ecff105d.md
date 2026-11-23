```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.diagnostics>
<sources>
<source name="ProcSharp.Tracing" switchName="MySourceSwitch"
switchType="System.Diagnostics.SourceSwitch">
<listeners>
<add name="xmlListener" />
<add name="delimitedListener" />
</listeners>
</source>
</sources>
<sharedListeners>
<add name="delimitedListener" delimiter=","
type="System.Diagnostics.DelimitedListTraceListener"
traceOutputOptions="DateTime, ProcessId"
initializeData="c:/logs/trace.txt">
<filter type="System.Diagnostics.EventTypeFilter"
initializeData="Warning" />
</add>
<add name="xmlListener"
type="System.Diagnostics.XmlWriterTraceListener"
traceOutputOptions="None"
initializeData="c:/logs/mytrace.xml">
<filter type="System.Diagnostics.SourceFilter"
initializeData="ProcSharp.Diagnostics" />
</add>
</sharedListeners>
<switches>
<add name="MySourceSwitch" value="Verbose"/>
</switches>
</system.diagnostics>
</configuration>
```

The tracing architecture can be extended. Just as you can write a custom listener derived from the base class TraceListener, you can create a custom filter derived from TraceFilter. With that capability, you can create a filter that specifies writing trace messages depending, for example, on the time, on an exception that occurred lately, or on the weather.

# Correlation

With trace logs, you can see the relationship of different methods in several ways. To see the call stack of the trace events, a configuration only needs to track the call stack with the XML listener. You can also define a logical call stack that can be shown in the log messages, and you can define activities to map trace messages.

To show the call stack and the logical call stack with the trace messages, the XmlWriterTraceListener can be configured to the corresponding traceOutputOptions. The MSDN documentation (http://msdn.microsoft.com/en-us/library/System.Diagnostics.XmlWriterTraceListener(v=vs.110).aspx) provides details about all the other options you can configure for tracing with this listener.

```
<sharedListeners>
<add name="xmlListener" type="System.Diagnostics.XmlWriterTraceListener"
traceOutputOptions="LogicalOperationStack, Callstack"
initializeData="c:/logs/mytrace.xml" />
</sharedListeners>
```

So you can see the correlation with trace logs, in the Main method a new activity ID is assigned to the CorrelationManager by setting the ActivityId property. Events of type TraceEventType.