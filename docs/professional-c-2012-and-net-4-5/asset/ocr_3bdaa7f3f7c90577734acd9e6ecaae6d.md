The -o option defines the output file, and the -ets option sends the command directly to the event trace system without scheduling:

```
logman start mysession -p {9A6DA01A-PICID-48BD-8997-02C287B9625}
-o mytrace.etl -ets
```

After running the application, the trace session can be stopped with the stop command:

```
logman stop mysession -ets
```

The log file is in a binary format. To get a readable representation, the utility tracerpt can be used. With this tool it's possible to extract CSV, XML, and EVTX formats, as specified with the -of option:

```
tracerpt mytrace.etl -o mytrace.xml -of XML
```

> NOTE The command-line tools logman and tracerpt are included with the Windows operating system.

# EVENT LOGGING

System administrators use the Event Viewer to get critical messages about the health of the system and applications, and informational messages. You should write error messages from your application to the event log so that the information can be read with the Event Viewer.

Trace messages can be written to the event log if you configure the EventLogTraceListener class. The EventLogTraceListener has an EventLog object associated with it to write the event log entries. You can also use the EventLog class directly to write and read event logs.

In this section, you explore the following:

+   - Event-logging architecture
+   - Classes for event logging from the System.Diagnostics namespace
+   - Adding event logging to services and other application types
+   - Creating an event listener with the EnableRaisingEvents property of the EventLog class
+   - Using a resource file to define messages

Figure 20-5 shows an example of a log entry resulting from a failed access with Distributed COM.

![](bbox=[0.1, 0.7, 0.5, 0.93])

FIGURE 20-5