+   4. Using Notepad, open the 318K.txt file.
+   
+   This file is in the same format as the 298K.txt file. It contains the results of deflection tests that were performed at a temperature of 318 Kelvin. Notice that the final few lines do not contain any deflection data because the test was halted at a force of 1,000 kN.

+   5. Close Notepad.

+   6. Using Notepad, open the 338K.txt file.
+   
+   This file is similar to the other two. It contains the results of deflection tests that were performed at a temperature of 338 Kelvin. The test was halted at a force of 800 kN.

+   7. Close Notepad.

# Task 2: Open the starter project and examine the StressData type

+   1. Using Visual Studio, open the GenerateGraph solution in the E:\\Labfiles\\Lab 15\\Starter\\GenerateGraph folder.
+   a. On the File menu, point to Open, and then click Project/Solution.
+   b. In the Open Project dialog box, move to the E:\\Labfiles\\Lab 15\\Starter\\GenerateGraph folder.
+   c. Click GenerateGraph.sln, and then click Open.

+   2. Open the StressData.cs file.
+   • In Solution Explorer, double-click StressData.cs.
+   The StressData type acts as a container for the stress data for a given temperature. It contains the following public properties:
+   • Temperature. This is a short value that records the temperature of the test.
+   • Data. This is a Dictionary collection that holds the data. The stress value is used as the key into the dictionary, and the item data is the deflection.
+   The StressData class also overrides the ToString method, which returns a formatted string that lists the stress test data that is stored in the object.

# Task 3: Examine the GraphWindow test harness

+   1. Open the GraphWindow.xaml file: