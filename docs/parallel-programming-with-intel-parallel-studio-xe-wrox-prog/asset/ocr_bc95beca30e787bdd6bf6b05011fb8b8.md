Double-clicking the hotspot brings up the Source view of the hotspot (see Figure 9-6).

![](bbox=[0.153, 0.162, 0.843, 0.353])

FIGURE 9-5: Source code view of CPU usage

![](bbox=[0.153, 0.412, 0.903, 0.603])

FIGURE 9-6: The biggest hotspot in the code

Notice the following:

+   - The PrintProgress function has three hotspots, at lines 18, 19, and 22. Line 18 is the biggest hotspot, with a CPU Time of just over 46 seconds.

+   - Lines 18 and 22 have significant amounts of Wait Time by Utilization. This is discussed more in the section “Analyzing the Timeline.”

+   - The stack pane (on the right) reports five stacks, and that the current stack contributes to 80.2% of the hotspot. If you toggle through the five stacks, by clicking the arrow (next to “1 of 5”), the other stacks are reported as contributing 10.1%, 7.6%, 2.0%, and 0.1%. In this program, the call stack information is not needed for tuning purposes, but you may find it useful when you analyze other programs.