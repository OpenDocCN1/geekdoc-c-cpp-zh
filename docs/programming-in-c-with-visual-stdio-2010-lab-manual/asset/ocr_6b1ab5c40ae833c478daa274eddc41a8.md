These list boxes are already included in the user interface; they appear in the lower part of the window. The user can select the values in these list boxes to change the appearance of the graph that is displayed.

Your code should resemble the following code example.

```
```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...

    // Get the preferred colors and orientation
    string selectedEuclidColor =
        ((ListBoxItem)this.euclidColor.SelectedItem).
        Content.ToString();
    string selectedSteinColor =
        ((ListBoxItem)this.steinColor.SelectedItem).
        Content.ToString();

    Orientation orientation;
    if (this.chartOrientation.SelectedIndex == 0)
    {
        orientation = Orientation.Vertical;
    }
    else
    {
        orientation = Orientation.Horizontal;
    }

    DrawGraph(timeEuclid, timeStein, orientation: orientation,
        colorStein: selectedSteinColor,
        colorEuclid: selectedEuclidColor);
}
...
```
```

+   3. Build the solution and correct any errors:
+   * On the Build menu, click Build Solution. Correct any errors.

+   4. Run the GreatestCommonDivisor application:
+   * On the Debug menu, click Start Debugging.

+   5. In the GreatestCommonDivisor application, in the MainWindow window, in the first two boxes, type the values 298467352 and 569484