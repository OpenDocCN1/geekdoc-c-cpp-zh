+   3. Press Ctrl+F5 to run the program.
+   4. Compare the picture with the one in Activity 11-1. You should notice degradation in quality.
+   5. Use the PDE to see if any data races still exist. (See steps 2–5 of Activity 11-4.)

# IDB-Linux

+   6. Open the build_with_openmp.cpp file and replace the draw_task function with the code in Listing 11-2.
+   7. Build the debug version:
+   ```
+   export CXXFLAGS="-debug parallel"
+   make build_openmp_debug
+   ```
+   8. Run the program:
+   ```
+   ./tachyon_with_openmp dat/balls.dat
+   ```
+   9. Compare the picture with the one in Activity 11-1. You should notice degradation in quality.
+   10. Use the Debugger to see if any data races still exist. (See steps 2–5 of Activity 11-4.)

Using the suppress filters presents a straightforward model of detecting and finding data races in the code. However, this mode has as a side effect: there will be a high performance penalty because every file is taking part in the data sharing detection. A more efficient way is to use focus filters.

# Using Focus Filters to Examine a Selected Portion of Code

When working with more complex examples, focusing on a specific region may be a more efficient way of working. In the suppression mode, data race detection is applied to every file that has been instrumented with the Intel compiler. This can lead to a large number of events being generated that have to be examined. If you are working on a large project written by several developers, you may want to focus on just the code that you have written. You can do this in the debugger by setting it to focus mode.

To enable focus mode, choose Use Filter Set (Focus)  Focus in the Thread Data Sharing Events window (see Figure 11-13).

Before adding and creating any filters, you could modify the code example to fix some of the data races you are already aware of. In Listing 11-3, the serial and ison stack variables are declared to be firstprivate in the #pragma omp statement. By doing this, each thread gets its own initialized copy of those variables.