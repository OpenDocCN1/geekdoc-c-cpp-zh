+   2. Remove the comment, and add a private method named CreateTestCases. The CreateTestCases method should accept no parameters and return an array of StressTestCase objects. Your code should resemble the following code example.

```
...
public partial class MainWindow : Window
{
    ...
    private StressTestCase[] CreateTestCases()
    {
    }
}
...
```

+   3. In the CreateTestCases method, add code to create an array of StressTestCase objects named stressTestCases. The array should be able to hold 10 objects. Your code should resemble the following code example.

```
...
private StressTestCase[] CreateTestCases()
{
    StressTestCase[] stressTestCases = new StressTestCase[10];
}
...
```

+   4. Add code to generate 10 StressTestCase objects, and store each of them in the stressTestCases array. Use the following table to determine the parameters to pass to the constructor for each instance.

| Array position | Material | CrossSection | Length | Height | Width |
|---|---|---|---|---|---|
| 0 | Use default constructor | | | | |
| 1 | Material.Composite | CrossSection.CShaped | 3500 | 100 | 20 |
| 2 | Use default constructor | | | | |
| 3 | Material.Aluminium | CrossSection.Box | 3500 | 100 | 20 |
| 4 | Use default constructor | | | | |
| 5 | Material.Titanium | CrossSection.CShaped | 3600 | 150 | 20 |