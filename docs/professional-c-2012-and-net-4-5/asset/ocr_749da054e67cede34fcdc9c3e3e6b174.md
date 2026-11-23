```
private static void Foo()
{
    Trace.CorrelationManager.StartLogicalOperation("Foo operation");
    trace.TraceEvent(TraceEventType.Verbose, 0, "running Foo");
    Trace.CorrelationManager.StopLogicalOperation();
}
```

The task that is created from within the StartActivityA method runs the method WorkForATask. Here, only simple trace events with start and stop information, and verbose information, are written to the trace:

```
private static void WorkForATask()
{
    trace.TraceEvent(TraceEventType.Start, 0, "WorkForATask started");
    trace.TraceEvent(TraceEventType.Verbose, 0, "running WorkForATask");
    trace.TraceEvent(TraceEventType.Stop, 0, "WorkForATask completed");
}
```

To analyze the trace information, the tool Service Trace Viewer, svctraceviewer.exe, can be started. This tool is mainly used to analyze WCF traces, but you can also use it to analyze any trace that is written with the XmlWriterTraceListener. Figure 20-3 shows the Activity tab of Service Trace Viewer, with each activity displayed on the left, and the events displayed on the right. When you select an event you can choose to display either the complete message in XML or a formatted view. The latter displays basic information, application data, the logical operation stack, and the call stack in a nicely formatted manner.

![](bbox=[0.1, 0.49, 0.75, 0.86])

FIGURE 20-3