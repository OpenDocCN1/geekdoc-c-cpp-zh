+   - Temperature. This is a short field that contains the temperature, in Kelvin, at which the test was performed.
+   - AppliedStress. This is another short field that specifies the stress, in kiloNewtons (kN), that was applied during the test.
+   - Deflection. This is another short field that specifies the deflection of the girder, in millimeters (mm), when the stress was applied.

The TestResult type implements the IComparable interface. The comparison of test data is based on the value of the Deflection field.

Your code should resemble the following code example.

```
public partial class DataAnalyzer : Window
{
    // Declare a string variable to hold the name of the file
    // that contains the stress test data.
    private const string stressDataFilename =
        @"E:\LabFiles\Lab 14\StressData.dat";

    // Declare a Tree variable to hold the loaded data.
    private Tree<TestResult> stressData = null;

    public DataAnalyzer()
    {
        ...
    }
}
```

# Task 3: Add a method to read the test data

+   1. In the task list, locate the TODO - Add a method to read the contents of the StressData file task, and then double-click this task.
+   2. Delete the TODO - Add a method to read the contents of the StressData file comment, and then add the method in the following code example, which is named ReadTestData. This method reads the stress data from the file and populates the Tree object. It is not necessary for you to fully understand how this method works, so you can either type this code manually, or you can use the Mod14ReadTestData code snippet.

```
private void ReadTestData()
{
    // Open a stream over the file that holds the test data.
    using (FileStream readStream =
        File.Open(stressDataFilename, FileMode.Open))
    {

```