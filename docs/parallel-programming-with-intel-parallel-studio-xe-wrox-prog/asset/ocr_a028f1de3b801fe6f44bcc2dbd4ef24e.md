+   4. Create a new project named Chapter 6.
+      a. Select File > New > Project.
+      b. In the Project Properties dialog, make sure the Application Field points to your Mandelbrot application.

+   5. Carry out a Hotspot Analysis by selecting File > New > Hotspot Analysis.

# Dealing with the Lack of Symbol Visibility

You've already seen in the previous activities that functions disappear because of compiler inlining. Adding the /Qbi option to the build improves visibility.

+   6. Repeat steps 2 to 5, using the following compiler options. You should notice an improvement in what you see.

```
icl -O2 /Qipo /zi /Qbi wtlme.e main.cpp mandelbrot.cpp ppm.cpp \
-o 6-4.exe
```

# Traversing Up the Call Stack

+   7. From the bottom-up view, double-click the largest hotspot. The source view should be displayed.

+   8. In the stack pane (on the right of the source view), manually trace back up the call stack (by double-clicking the call stack entries) until you find code that has a loop in it.

You should be able to find the best place to add parallelism by doing this manual stack traversal.

# Instructions for Linux Users

Refer to the section “Instructions for Linux Users” in Activity 6-1.

# Large or Long-Running Applications

In very large or long-running projects, the amount of data collected may grow to an unmanageable size. The postprocessing of the collected data (finalization) and opening and viewing very large data sets can become very sluggish and almost impractical to use.

# Reducing the Size of Data Collected

Some strategies for reducing the amount of data collected include:

+   Adjust the duration time estimate. Amplifier XE reduces the amount of samples it collects on very long runs. You can change the duration time estimate from “under 1 minute” to “over 3 hours,” with some intermediate values, as well.