The main tasks for this exercise are as follows:

+   1. Examine the data files.
+   2. Open the starter project and examine the StressData type.
+   3. Examine the GraphWindow test harness.
+   4. Copy data to an Office Excel worksheet.
+   5. Generate an Office Excel graph.
+   6. Complete the test harness.
+   7. Test the application.

# Task 1: Examine the data files

+   1. Using Windows Explorer, move to the E:\Labfiles\Lab 15 folder, and then verify that this folder contains the following three text files:
+      * 298K.txt
+      * 318K.txt
+      * 338K.txt
+   2. Using Notepad, open the 298K.txt file.
+      This file contains results from the deflection tests for steel girders that were subjected to various pressures at a temperature of 298 Kelvin. The number on a line by itself at the top of the file is the temperature at which the tests were performed (298). The remaining lines contain pairs of numbers; the numbers in each pair are separated by a comma. These numbers are the pressure applied, which is measured in kiloNewtons (kN), and the deflection of the girder, which is measured in millimeters.
+   3. Close Notepad.
+   4. Using Notepad, open the 318K.txt file.
+      This file is in the same format as the 298K.txt file. It contains the results of deflection tests that were performed at a temperature of 318 Kelvin. Notice that the final few lines do not contain any deflection data because the test was halted at a force of 1,000 kN.
+   5. Close Notepad.
+   6. Using Notepad, open the 338K.txt file.