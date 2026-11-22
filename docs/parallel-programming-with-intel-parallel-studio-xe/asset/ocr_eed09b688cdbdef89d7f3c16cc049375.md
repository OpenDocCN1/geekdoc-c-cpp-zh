+   - Advanced analysis
+   - General Exploration
+   - Memory Access
+   - Bandwidth
+   - Cycles and uOps
+   - Front-End Investigation

The profiling results are displayed graphically. A comparison of several results can be displayed side by side.

Advanced-level analysis relies on _event-based sampling_, which uses counters in the processor to measure how well your code performs. Read more in Chapter 12, "Event-Based Analysis with VTune Amplifier XE."

The first stage of the four-step tuning methodology (see Chapter 3) uses Amplifier to find code hotspots. In the final tuning step, Amplifier detects any parallel overhead and determines how parallel the code is.

All analyses should be carried out on the optimized version of your application.

> > Use Amplifier on the optimized version of your application.

# ## Hotspot Analysis

Hotspot analysis is used to find parts of the code that consume the most CPU activity. Hotspots are prime candidates for running in parallel (see Figure 2-8). The top part of the window gives a summary of the hotspots, the biggest being at the top of the list. To the far right is the call stack of the highlighted hotspot. The bottom of the window is a timeline view.

# ## Concurrency Analysis

The Concurrency analysis gives a summary of how parallel an application runs. _Concurrency_ is a measure of how many threads were running in parallel. The colored bars are a summary of how much time each function took, and the color of the bars indicates how much concurrency there is. You can filter the information in the graph by module, thread, processor, and utilization (see Figure 2-9).

# ## Locks and Waits Analysis

The Locks and Waits analysis shows where a program is waiting for synchronization. Two groups of synchronization objects are supported: objects used for synchronization between threads, and objects used with waits on I/O operations.