By double-clicking the stack pane on the right (see Figures 6-7 and 6-8), it is possible to traverse up the call stack until an appropriate place to add the parallelism is found, as in Figure 6-9.

![](bbox=[0.153, 0.183, 0.755, 0.343])

FIGURE 6-8: Source code view, one stack up

![](bbox=[0.153, 0.413, 0.755, 0.583])

FIGURE 6-9: Source code view, two stacks up

# ACTIVITY 6-4: CONDUCTING A HOTSPOT ANALYSIS WITH AMPLIFIER XE

In this activity you carry out a Hotspot analysis on the Mandelbrot program with Amplifier XE.

+   1. Make sure you have carried out Activity 6-1.
+   2. Rebuild the application, adding the /Zi flag to generate debug information:
+      `icl /O2 /Qipo /Zi ttime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-4.exe`
+   3. Start an Amplifier XE GUI from the command line:
+      `amplxe-gui`