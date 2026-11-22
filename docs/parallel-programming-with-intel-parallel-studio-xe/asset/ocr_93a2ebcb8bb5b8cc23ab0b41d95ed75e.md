# ACTIVITY 14-4: OPTIMIZING THE DIVISION

In this activity you build and run a version of the n-bodies simulation that has optimized division code and compare its CPI rate with and without this optimization. You can run this activity on Linux or Windows.

+   1. Carry out a Lightweight Hotspot analysis on the application you built in Activity 14-3:
+      - Select File > New > Lightweight Hotspots Analysis. Notice that we are using lightweight hotspots!
+      - In the Project Properties dialog, make sure the Application field points to your 14-3.exe application.
+      - Start the analysis.

+   2. Examine the results and make a note of the following:
+      - The elapsed time of the program
+      - The function name and CPU time of the biggest hotspot
+      - The CPI of the biggest hotspot (for a refresher on CPI, see Chapter 12, “Event-Based Analysis with VTune Amplifier XE”)
+   
+      You should see that one hotspot has a terrible CPI (a good CPI value should be less than 1).

+   3. Build the new application using the target 14-4. The main difference between this target and the previous target is the option -D_USE_RECIPROCAL_DIVIDE.

+   4. Run a new Lightweight Hotspot analysis using 14-4.exe for the Makefile.

+   5. The new executable, 14-4.exe, should have a shorter elapsed time than that of 14-3.exe. Calculate the speedup using the following formula:
+      speedup = new time \ old time

+   6. Compare the CPI rate and CPU time of the hotspot in 14-3.exe with the same source line in 14-4.exe. In the new executable the CPI should be lower, and the elapsed time shorter.

+   7. Optional. Search for all occurrences of the preprocessor macro USE_RECIPROCAL_DIVIDE in the source files, and see which new sources are included in the build when this macro is defined.