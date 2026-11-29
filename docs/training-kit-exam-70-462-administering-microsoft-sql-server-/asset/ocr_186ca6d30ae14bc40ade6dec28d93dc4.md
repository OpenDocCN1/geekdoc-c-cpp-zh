2. After Performance Monitor has opened in the navigation pane, expand Monitoring Tools and then click Performance Monitor.

Viewing counters in the graphical interface, as shown in Figure 9-2, is useful for looking at the immediate state of a system.

![](bbox=[0.18, 0.15, 0.73, 0.45])

FIGURE 9-2 Performance Monitor graphical interface

Although you can capture thousands of counters and tens of thousands of counter instances, you can use a small set of common counters to troubleshoot a variety of problems.

An individual counter is generally used in conjunction with other counters and additional information about your environment to diagnose a problem. Individual counters and groups of counters can direct you to an area of the system that might need further investigation but does not directly indicate a problem on the system. However, three counters indicate a system problem on their own:

+   - System Processor Queue Length
+   - Network Interface Output Queue Length
+   - Physical Disk Avg. Disk Queue Length

When the processor, network interface, or disk becomes overwhelmed with activity, processes need to wait for resources to become available. Each thread that has to wait for a resource incrementally increases the corresponding queue-length counter. For example, a processor queue length of eight indicates that there is insufficient processor capacity on the machine and that eight requests are waiting in a queue for a processor core to become available. Although the queue length can be greater than zero for very short durations, having any queue length greater than zero on a routine or extended basis means that you might have a hardware bottleneck that affects application performance.