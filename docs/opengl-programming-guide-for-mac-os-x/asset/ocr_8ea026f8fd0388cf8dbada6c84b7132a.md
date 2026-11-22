# Tuning Your OpenGL Application

After you design and implement your application, it is important that you spend some time analyzing its performance. The key to performance tuning your OpenGL application is to successively refine the design and implementation of your application. You do this by alternating between measuring your application, identifying where the bottleneck is, and removing the bottleneck.

If you are unfamiliar with general performance issues on the Macintosh platform, you will want to read Getting Started with Performance and Performance Overview. Performance Overview contains general performance tips that are useful to all applications. It also describes most of the performance tools provided with Mac OS X.

Next, take a close look at Instruments. Instruments consolidates many measurement tools into a single comprehensive performance-tuning application.

There are two tools other than OpenGL Profiler that are specific for OpenGL development—OpenGL Driver Monitor and OpenGL Shader Builder. OpenGL Driver Monitor collects real-time data from the hardware. OpenGL Shader Builder provides immediate feedback on vertex and fragment programs that you write.

For more information on these tools, see:

+   • OpenGL Tools for Serious Graphics Development
+   • Optimizing with Shark: Big Payoff, Small Effort
+   • Instruments User Guide
+   • Shark User Guide
+   • Real world profiling with the OpenGL Profiler
+   • OpenGL Driver Monitor User Guide
+   • OpenGL Shader Builder User Guide

The following books contain many techniques for getting the most performance from the GPU:

+   • GPU Gems: Programming Techniques, Tips and Tricks for Real Time Graphics, Randima Fernando. In particular, Graphics Pipeline Performance is a critical article for understanding how to find the bottlenecks in your OpenGL application.
+   • GPU Gems 2: Programming Techniques for High-Performance Graphics and General-Purpose Computation, Matt Pharr and Randima Fernando.

This chapter focuses on two main topics:

+   • “Gathering and Analyzing Baseline Performance Data” (page 142) shows how to use top and OpenGL Profiler to obtain and interpret baseline performance data.