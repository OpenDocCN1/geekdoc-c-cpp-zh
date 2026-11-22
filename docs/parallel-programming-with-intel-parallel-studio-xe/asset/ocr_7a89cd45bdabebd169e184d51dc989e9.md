# ACTIVITY 14-3: BUILDING THE HASHED OCTREE SOLUTION

In this activity you build and run the hashed octree version of the n-bodies simulation. You can run this activity on Linux or Windows.

+   1. Build the application using the target 14-3 for the Makefile. The main difference between this target and the previous target is the option -DHASHTREE.

+   2. Run the new executable 14-3.exe. It should run quicker than the octree version you ran in Activity 14-2.

+   3. Carry out a Hotspots analysis and confirm the name of the hotspot (by repeating step 8 of Activity 14-1, but don't forget to change the name of the application to 14-3.exe in the project properties window).

+   4. Optional. Search for all occurrences of the preprocessor macro HASHTREE in the source files, and see which new sources are included in the build when this macro is defined.

# ARCHITECTURAL TUNING

Once you have suitably tuned the heuristics of the application, it's time to turn your attention to the architectural bottlenecks. Amplifier XE is used to perform the architectural analysis. A number of predefined analysis types are available for architectural analysis, including the following event-based types, which are targeted for Intel micro-architecture (see Chapter 12, “Event-Based Analysis with VTune Amplifier XE,” for more details):

+   Lightweight Hotspots — Event-based sampling that captures the amount of time you spend in different parts of your code. This is different from the Hotspots analysis you have already used in Activities 14-1, 14-2, and 14-3 in that it does not collect any stack information.

+   General Exploration — Event-based sampling collection that provides a wide spectrum of hardware-related performance metrics

+   Memory Access — Event-based analysis that helps you understand where the memory access issues affect the performance of your application

+   Bandwidth — Event-based analysis that helps you understand where the bandwidth issues affect the performance of your application

+   Cycles and uOps — Event-based analysis that helps you understand where the uOp flow issues affect the performance of your application

As you become more experienced in architectural analysis, it is sometimes possible to guess what the likely bottlenecks will be. In the n-bodies code, the efficiency of the arithmetic operations, such as division, and how memory is used are at the top of the list of suspects you should investigate.

Within the identified hotspot function, there is code that contains several divisions:

```
// compute the unit vector from j to i
double ud[3];
```