# Solution

When the event is detected, trigger a mechanism that is able to request the initiation of the information process on an appropriate information node.

This mechanism is called an information trigger. It is responsible for monitoring for a particular type of event, capturing details of the event, and the context in which it occurred, into an INFORMATION EVENT structure and initiating a new instance of an appropriate information process. The information event is used to pass the context onto the information process as the information process starts up. This is shown in Figure 7.2.

![](bbox=[0.056, 0.305, 0.5, 0.625])

Figure 7.2 Information Trigger solution.

The numbers on the diagram in Figure 7.2 refer to these notes:

+   1. The information trigger detects the event.
+   2. The information trigger gathers information about the event into an information event structure.
+   3. The information trigger initiates the information process and passes the information event to it.