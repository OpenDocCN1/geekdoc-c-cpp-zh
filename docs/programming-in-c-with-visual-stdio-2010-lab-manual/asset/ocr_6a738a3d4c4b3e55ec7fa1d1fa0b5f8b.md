a. In the Test View window, select the FindGCDEuclidTest and FindGCDSteinTest tests, right-click, and then click Run Selection.

b. In the Test Results window, verify that the tests passed.

# Exercise 4: Displaying Results Graphically

# Task 1: Open the starter project

+   • Open the Charting solution in the E:\Labfiles\Lab 3\Ex4\Starter folder.

This solution contains a completed copy of the code from Exercise 3:

+   a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.

+   b. In the Open Project dialog box, move to the E:\Labfiles\Lab 3\Ex4 \Starter folder, click Charting.sln, and then click Open.

# Task 2: Display the algorithm timings graphically

+   1. Open the MainWindow.xaml.cs file:

+   • In Solution Explorer, double-click MainWindow.xaml.cs.

+   2. In the FindGCD_Click method, locate the Call DrawGraph comment, and add a call to the DrawGraph method, using the timeEuclid and timeStein variables as parameters.

Your code should resemble the following code example.

```
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...
    DrawGraph(timeEuclid, timeStein);
}
...
```

+   3. Build the solution and correct any errors:

+   • On the Build menu, click Build Solution. Correct any errors.

+   4. Run the GreatestCommonDivisor application:

+   • On the Debug menu, click Start Debugging.