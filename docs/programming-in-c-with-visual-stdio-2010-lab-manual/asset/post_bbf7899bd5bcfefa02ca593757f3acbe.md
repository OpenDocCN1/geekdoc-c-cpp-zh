
```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.MASS;
```

- 16. Modify the constructor to set the measurementType field to DeviceType.MASS:
  - Modify the code to resemble the following code example.

```
public MeasureMassDevice(Units deviceUnits)
{
    unitsToUse = deviceUnits;
    measurementType = DeviceType.MASS;
}
```

- 17. Modify the MetricValue method signature to indicate that it overrides the abstract method in the base class:
  - Modify the code to resemble the following code example.

```
public override decimal MetricValue()
{
    ...
}
```

- 18. Modify the ImperialValue method signature to indicate that it overrides the abstract method in the base class:
  - Modify the code to resemble the following code example.

```
public override decimal ImperialValue()
{
    ...
}
```

- 19. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

## Task 7: Test the classes by using the test harness

In this task, you will check that the MeasureLengthDevice and MeasureMassDevice classes still work as expected.

- 1. Start the Exercise3TestHarness application:
  - On the Debug menu, click Start Without Debugging.
- 2. Choose Imperial, choose Mass Device, and then click Create Instance.
- 3. Click Start Collecting.
- 4. Wait for 10 seconds to ensure that the emulated device has generated some values before you perform the following steps.
- 5. Click Get Metric Value and Get Imperial Value to display the metric and imperial value of the latest measurement that the device has taken.
- 6. Click Get Raw Data, and then verify that the imperial value that the previous step displayed is listed in the raw data values. (The value can appear at any point in the list.)
- 7. Click Stop Collecting.
- 8. Choose Metric, choose Length Device, and then click Create Instance.
- 9. Click Start Collecting. This button starts the new device object.
- 10. Wait for 10 seconds.
- 11. Click Get Metric Value and Get Imperial Value to display the metric and imperial value of the latest measurement that the device has taken.
- 12. Click Get Raw Data, and then verify that the metric value that the previous step displayed is listed in the raw data values. (The value can appear at any point in the list.)
- 13. Click Stop Collecting.
- 14. Close the Exercise 3 Test Harness window.
- 15. Close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.

## Module 9

## Lab Answer Key: Managing the Lifetime of Objects and Controlling Resources

Contents:

- Exercise 1: Implementing the IDisposable Interface
- Exercise 2: Managing Resources Used by an Object

## Lab 9: Managing the Lifetime of Objects and Controlling Resources

### Exercise 1: Implementing the IDisposable Interface

### Task 1: Open the starter project

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.
- 3. Import the code snippets from the E:\Labfiles\Lab 9\Snippets folder:
  - a. In Visual Studio, on the Tools menu, click Code Snippets Manager.
  - b. In the Code Snippets Manager dialog box, click Add.
  - c. In the Code Snippets Directory dialog box, move to the E:\Labfiles\Lab 9\Snippets folder, and then click Select Folder.
  - d. In the Code Snippets Manager dialog box, click OK.
- 4. Open the Module9 solution in the E:\Labfiles\Lab 9\Ex1\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, in the File name box, move to the E:\Labfiles\Lab 9\Ex1\Starter folder, click Module9.sln, and then click Open.

### Task 2: Create the ILoggingMeasuringDevice interface

In this task, you will develop the ILoggingMeasuringDevice interface. You will develop this new interface, which inherits from the existing IMeasuringDevice interface, rather than editing the existing interface to ensure compatibility with existing code.

- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.
- 2. Open the ILoggingMeasuringDevice.cs file:
  - In Solution Explorer, double-click ILoggingMeasuringDevice.cs.
- 3. Remove the TODO comment and declare an interface named ILoggingMeasuringDevice. The interface must be accessible from code in different assemblies.

Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    public interface ILoggingMeasuringDevice
    {
    }
}
```

- 4. Modify the interface to inherit from the IMeasuringDevice interface.

Your code should resemble the following code example.

```
public interface ILoggingMeasuringDevice : IMeasuringDevice
```

- 5. Add a method named GetLoggingFile that returns a string value to the interface. The method should take no parameters. The purpose of this method is to return the file name of the logging file used by the device. Add an XML comment that summarizes the purpose of the method.

Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    public interface ILoggingMeasuringDevice : IMeasuringDevice
    {
        /// <summary>
        /// Returns the file name of the logging file for the device.
        /// </summary>
        /// <returns>The file name for the logging file.</returns>
        string GetLoggingFile();
    }
}
```

- 6. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

### Task 3: Modify the MeasureDataDevice class to implement the ILoggingMeasuringDevice interface

In this task, you will modify the existing MeasureDataDevice class to implement the ILoggingMeasuringDevice interface. You will add code to enable logging and modify existing methods to use the logging functionality.

- 1. Open the MeasureDataDevice.cs file:
  - In Solution Explorer, double-click MeasureDataDevice.cs.
- 2. Remove the comment TODO: Modify this class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface above the MeasureDataDevice class. Modify the MeasureDataDevice class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface.
  Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    // TODO: Modify this class to implement the IDisposable interface.
    public abstract class MeasureDataDevice : ILoggingMeasuringDevice
    {
        ...
    }
}
```

- 3. In the task list, locate the comment TODO: Add fields necessary to support logging. Double-click this item to go to the relevant line in the MeasureDataDevice.cs file.
- 4. Remove the TODO comment and add a string field named loggingFileName. This field must be accessible to classes that inherit from this class. This field will store the file name and path for the log file.
  Your code should resemble the following code example.

```
...
protected DeviceType measurementType;
protected string loggingFileName;
// TODO: Add methods to implement the ILoggingMeasuringDevice
interface.
...
```

- 5. Add a TextWriter field named loggingFileWriter. This field should only be accessible to code in this class. You will use this object to write to a file.
  Your code should resemble the following code example.

```
...
protected string loggingFileName;
private TextWriter loggingFileWriter;
// TODO: Add methods to implement the ILoggingMeasuringDevice
interface
...
```

- 6. In the task list, locate the comment TODO: Add methods to implement the
  ILoggingMeasuringDevice interface. Double-click this comment to go to the
  relevant line in the MeasureDataDevice.cs file.
- 7. Remove the TODO comment and add the GetLoggingFile method defined in
  the ILoggingMeasuringDevice interface. The method should take no
  parameters and return the value in the loggingFileName field.
  Your code should resemble the following code example.

```
...
private TextWriter loggingFileWriter;
public string GetLoggingFile()
{
    return loggingFileName;
}
...
```

- 8. In the task list, locate the comment TODO: Add code to open a logging file
  and write an initial entry. Double-click this comment to go to the relevant
  line in the MeasureDataDevice.cs file.
