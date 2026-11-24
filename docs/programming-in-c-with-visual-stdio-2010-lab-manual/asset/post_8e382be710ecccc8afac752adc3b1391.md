
- 7. Open the MainWindow.xaml.cs file:
  - In Solution Explorer, double-click MainWindow.xaml.cs.

- 8. In the FindGCD_Click method, modify each of the calls to the FindGCDEuclid method and the FindGCDStein method to use the updated method signatures, as follows:
  - a. For calling the Euclid algorithm, create a long variable called timeEuclid.
  - b. For calling the Stein algorithm, create a long variable called timeStein.
  - c. Format the results displayed in the labels as the following code example shows.

```
[Euclid]
Euclid: result, Time (ticks): result
[Stein]
Stein: result, Time (ticks): result
```

Your code should resemble the following code example.

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    long timeEuclid;
    long timeStein;

    // Do the calculations
    this.resultEuclid.Content =
        String.Format("Euclid: {0}, Time (ticks): {1}",
        GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber,
        out timeEuclid), timeEuclid);
    this.resultStein.Content = String.Format("Stein: {0}, Time
    (ticks): {1}", GCDAlgorithms.FindGCDStein(firstNumber,
    secondNumber, out timeStein), timeStein);
}
```

- 9. Comment out the code that calls the overloaded versions of the FindGCDEuclid method.

Your code should resemble the following code example.

```
...
else if (sender == findGCD3) // Euclid for three integers
{
    // this.resultEuclid.Content = String.Format("Euclid: {0}",
    // GCDAlgorithms.FindGCDEuclid(firstNumber,
// secondNumber, thirdNumber});
}
else if (sender == findGCD4) // Euclid for four integers
{
    // this.resultEuclid.Content = String.Format("Euclid: {0}",
    //     GCDAlgorithms.FindGCD4Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber));
    this.resultStein.Content = "N/A";
}
else if (sender == findGCD5) // Euclid for five integers
{
    // this.resultEuclid.Content = String.Format("Euclid: {0}",
    //     GCDAlgorithms.FindGCD4Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber, fifthNumber));
    this.resultStein.Content = "N/A";
}
...
```

- 10. Open the GCDAlgorithmsTest.cs file:
  - In Solution Explorer, double-click GCDAlgorithmsTest.cs.

- 11. Modify the FindGCD4EuclidTest and FindGCDSteinTest methods to use the new method signatures. Comment out the methods FindGCD4EuclidTest1, FindGCD4EuclidTest2, and FindGCD4EuclidTest3

Your code should resemble the following code example.

```
[TestClass()]
public class GCDAlgorithmsTest
{
    ...
    [TestMethod()]
    public void FindGCD4EuclidTest()
    {
        int a = 298467352;
        int b = 569484;
        long time;
        int expected = 4;
        int actual;
        actual = GCDAlgorithms.FindGCD4Euclid(a, b, out time);
        Assert.AreEqual(expected, actual);
    }
...
[TestMethod()]
public void FindGCDSteinTest()
{
    int u = 298467352;
    int v = 569484;
    long time;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v, out time);
    Assert.AreEqual(expected, actual);
}
}
```

- 12. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

- 13. Run the GreatestCommonDivisor application:
  - On the Debug menu, click Start Debugging.

- 14. In the GreatestCommonDivisor application, in the MainWindow window, in the first two boxes, type the values 298467352 and 569484 and then click Find GCD (2 Integers). The result of 4 should be displayed. The time reported for Euclid's algorithm should be approximately three times more than that for Stein's algorithm.

> **Note:** The bigger the difference between the two values, the more efficient Stein's algorithm becomes compared to Euclid's. If you have time, try experimenting with different values.

- 15. Close the GreatestCommonDivisor application:
  - On the Debug menu, click Stop Debugging.

- 16. Open the Test View window and refresh the display if the unit test is not listed:
  - a. On the Test menu, point to Windows, and then click Test View.
  - b. In the Test View window, click the Refresh button.

- 17. Run the FindGCDEuclidTest and FindGCDSteinTest methods and verify that the tests ran successfully:
  - a. In the Test View window, select the FindGCDEuclidTest and FindGCDSteinTest tests, right-click, and then click Run Selection.
  - b. In the Test Results window, verify that the tests passed.

## Exercise 4: Displaying Results Graphically

### Task 1: Open the starter project

- Open the Charting solution in the E:\Labfiles\Lab 3\Ex4\Starter folder.

This solution contains a completed copy of the code from Exercise 3:

- a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
- b. In the Open Project dialog box, move to the E:\Labfiles\Lab 3\Ex4\Starter folder, click Charting.sln, and then click Open.

### Task 2: Display the algorithm timings graphically

- 1. Open the MainWindow.xaml.cs file:
  - In Solution Explorer, double-click MainWindow.xaml.cs.

- 2. In the FindGCD_Click method, locate the Call DrawGraph comment, and add a call to the DrawGraph method, using the timeEuclid and timeStein variables as parameters.

Your code should resemble the following code example.

```
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...
    DrawGraph(timeEuclid, timeStein);
}
...
```

- 3. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

- 4. Run the GreatestCommonDivisor application:
  - On the Debug menu, click Start Debugging.

- 5. In the GreatestCommonDivisor application, in the MainWindow window, in the first two boxes, type the values 298467352 and 569484 and then click **Find GCD (2 Integers)**. The result of 4 should be displayed. The time reported for both algorithms should be represented by a simple bar graph in the window.

- 6. Close the GreatestCommonDivisor application:
  - On the Debug menu, click Stop Debugging.

### Task 3: Modify the DrawGraph method

- 1. In the MainWindow class, locate the DrawGraph method and add the following three optional parameters:
  - a. A parameter called orientation of type Orientation with a default value of Orientation.Horizontal.
  - b. A parameter called colorEuclid of type string with a default value of "Red".
  - c. A parameter called colorStein of type string with a default value of "Blue".

Your code should resemble the following code example.

```
private void DrawGraph(long euclidTime, long steinTime,
    Orientation orientation = Orientation.Horizontal,
    string colorEuclid = "Red",
    string colorStein = "Blue")
{
    ...
}
```

- 2. In the DrawGraph method, locate the Use optional orientation parameter comment, and remove the existing declaration of the orientation variable.

- 3. Locate the Use optional color parameters comment, and modify the assignment of the bEuclid and bStein variables to use the optional parameters in the method signature. To do this, you will need to use the BrushConverter class and the ConvertFromString instance method as shown in the following code example.

```
private void DrawGraph(long euclidTime, long steinTime,
Orientation orientation = Orientation.Horizontal,
string colorEuclid = "Red",
string colorStein = "Blue")
{
...
BrushConverter bc = new BrushConverter();
Brush bEuclid = (Brush)bc.ConvertFromString(colorEuclid);
Brush bStein = (Brush)bc.ConvertFromString(colorStein);
...
}
...
```

- 4. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

- 5. Run the GreatestCommonDivisor application:
  - On the Debug menu, click Start Debugging.

- 6. In the GreatestCommonDivisor application, in the MainWindow window, in the first two boxes, type the values 298467352 and 569484 and then click Find GCD (2 Integers). The graph should be displayed as before, except the DrawGraph method call is now using the default parameter values, and the graph is displayed as a pair of red and blue vertical bars.

- 7. Close the GreatestCommonDivisor application:
  - On the Debug menu, click Stop Debugging.

### Task 4: Modify the code that calls the DrawGraph method

- 1. Open the MainWindow.xaml.cs file:
  - In Solution Explorer, double-click MainWindow.xaml.cs.

- 2. In the FindGCD_Click method, locate the Modify the call to DrawGraph to use the optional parameters comment, and modify the DrawGraph method call to use the orientation, colorEuclid, and colorStein optional parameters as follows:
  - a. orientation - set to the selected value of the chartOrientation list box.
  - b. colorEuclid - set to the selected item of the euclidColor list box.
  - c. colorStein - set to the selected item of the steinColor list box.
