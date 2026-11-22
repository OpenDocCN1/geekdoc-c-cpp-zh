# ACTIVITY 8-1: DETECTING AND FIXING A DEADLOCK

In this activity you use Inspector XE to detect and fix a deadlock. You can run this activity on Linux or Windows.

# Building and Running the Program

+   1. Copy the source code in Listing 8-4 into a file named pi.cpp.
+   2. Open an Intel Parallel Studio XE command prompt.
+   3. Build the program with the following command:

# WINDOWS

```
icl /Od /Qopenmp /Zi pi.cpp -o 8-1.exe
```

# LINUX

```
icc -O0 -qopenmp -g pi.cpp -o 8-1.exe
```

+   4. Run the program:
+   8-1.exe

You should see that the program will hang.

# Detecting and Fixing the Deadlock

+   5. Start the Inspector XE GUI from the command line:
+   inspxe-gui
+   6. Create a new project named Chapter 8:
+   > Select File > New > Project.
+   > In the Project Properties dialog, fill in the application details.
+   7. Carry out a Detect Deadlocks analysis:
+   > Select File > New > Analysis.
+   > Highlight the Detect Deadlocks analysis.
+   > Make sure the Terminate on Deadlock box is selected.
+   > Click the Start button.
+   8. After the analysis is displayed, look at the problem(s) reported to ensure you understand the issue.
+   9. Fix the deadlock issue by editing lines 48 and 61 of pi.cpp to look like this:
+   48:    SafeAdd(sum1, sum2, lock1, lock2);
+   61:    SafeAdd(sum1, sum2, lock1, lock2);
+   10. Rebuild the application (see step 3 and step 4) and then run the program. The program should run to completion without hanging.
+   11. Rerun the deadlock analysis (see step 7). No errors should be reported.

In this activity you used Detect Deadlocks analysis to find the deadlock. The program also has a data race, but it was not detected. In Activity 8-2, you use Inspector XE to detect and fix the data race.