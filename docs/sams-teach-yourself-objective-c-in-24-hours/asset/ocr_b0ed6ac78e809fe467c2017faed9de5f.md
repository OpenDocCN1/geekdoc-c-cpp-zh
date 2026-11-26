![](bbox=[0.086, 0.106, 0.885, 0.453])

FIGURE 24.2
Use debug gauges for memory utilization.

On top of this, if you close a document, you expect a CPU spike for the close operation and a fairly rapid drop in memory use as the document objects are released. Every app is different, but in general as you close or dismiss items, you should see a decrease in memory.

NOTE
This is not an absolute rule because sometimes you deliberately leave objects around so that they can be brought back onscreen quickly. To properly debug your app, you have to understand what it does so that you have a good feeling for when memory and CPU usage should go up, stay up, and go down.

# Monitoring Energy

On a Mac, you see the Energy Impact gauge, as shown in parts (a) and (b) of Figure 24.3.

The Energy Impact timeline is particularly useful because it not only shows you the Utilization, Napping, and CPU Wake Overhead, but it also indicates periods when energy is impacted by App Nap Prevention, Idle Wake Prevention, and other events (those are the Xs below the timeline). The Energy Impact timeline is useful if you are exercising your app and noticing how it behaves in response to your actions. It’s also useful when you think nothing is happening and notice that you’re running down the battery (timers are often a culprit here). Unlike CPU and