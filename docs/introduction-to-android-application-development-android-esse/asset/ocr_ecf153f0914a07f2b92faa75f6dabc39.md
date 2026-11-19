![](bbox=[0.22, 0.1, 0.83, 0.4])

Figure C.5 Using the Device Monitor Allocation Tracker pane.

+   3. Switch to the Allocation Tracker pane on the right pane.

+   4. Click the Start Tracking button to start tracking memory allocations and the Get Allocations button to get the allocations at a given time.

+   5. To stop tracking allocations, click the Stop Tracking button.

For example, in Figure C.5, we see the Allocation Tracker pane contents for an application running on the emulator.

The Android documentation has a brief tutorial on how to capture a heap dump with Device Monitor, including instructions on how to view the heap dump using the Memory Analyzer tool here: http://d.android.com/tools/debugging/debugging-memory.html#HeapDump. In addition, the Android developer website has a write-up on memory analysis at http://android-developers.blogspot.com/2011/03/memory-analysis-for-android.html.

# Viewing Network Statistics

You can use Device Monitor to analyze the network usage of your applications. This tool is useful for providing information about when your application performs network data transfers. The Android class TrafficStats is used to add network statistics analysis code to your application. To distinguish among different types of data transfers in your application, you simply apply a TrafficStats tag in your code before executing the transfer. Knowing network statistics should help you make better decisions about how to optimize your network data transfer code. In Figure C.6, we see the Network Statistics pane contents for a hardware device.