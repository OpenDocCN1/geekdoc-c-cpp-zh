```
BrushConverter bc = new BrushConverter();
Brush bEuclid = (Brush)bc.ConvertFromString(colorEuclid);
Brush bStein = (Brush)bc.ConvertFromString(ColorStein);
...
```

+   4. Build the solution and correct any errors:
+   * On the Build menu, click Build Solution. Correct any errors.

+   5. Run the GreatestCommonDivisor application:
+   * On the Debug menu, click Start Debugging

+   6. In the GreatestCommonDivisor application, in the MainWindow window, in the first two boxes, type the values 298467352 and 569484 and then click Find GCD (2 Integers). The graph should be displayed as before, except the DrawGraph method call is now using the default parameter values, and the graph is displayed as a pair of red and blue vertical bars.

+   7. Close the GreatestCommonDivisor application:
+   * On the Debug menu, click Stop Debugging.

# Task 4: Modify the code that calls the DrawGraph method

+   1. Open the MainWindow.xaml.cs file:
+   * In Solution Explorer, double-click MainWindow.xaml.cs.

+   2. In the FindGCD_Click method, locate the Modify the call to Drawgraph to use the optional parameters comment, and modify the DrawGraph method call to use the orientation, colorEuclid, and colorStein optional parameters as follows:
+   a. orientation—set to the selected value of the chartOrientation list box.
+   b. colorEuclid—set to the selected item of the euclidColor list box.
+   c. colorStein—set to the selected item of the steinColor list box.

These list boxes are already included in the user interface; they appear in the lower left part of the window. The user can select the values in these list boxes to change the appearance of the graph that is displayed.
Your code should resemble the following code example.