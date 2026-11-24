
- 14. Click Get Raw Data, and then verify that the metric value that the previous step displayed is listed in the raw data values. (The value can appear at any point in the list).
- 15. Click Stop Collecting
- 16. Close the Exercise 2 Test Harness window.

## Exercise 3: Creating an Abstract Class

In this exercise, you will define a class called MeasureMassDevice, which also implements the IMeasuringDevice interface. You will notice that, although the MetricValue and ImperialValue methods are implemented slightly differently from the MeasureLength class, StartCollecting, StopCollecting, GetRawData, and GetMeasurements methods are identical. Code duplication is never a good thing, and can lead to maintenance difficulties. Consequently, you will create an abstract class called MeasureDataDevice that provides default implementations of the duplicated methods. Students will modify the MeasureLengthDevice and MeasureMassDevice classes to inherit from this class.

The main tasks in this exercise are as follows:

- 1. Open the starter project.
- 2. Create the MeasureMassDevice class.
- 3. Update the test harness.
- 4. Test the MeasureMassDevice class by using the test harness.
- 5. Create the MeasureDataDevice abstract class.
- 6. Modify the MeasureLengthDevice and MeasureMassDevice classes to inherit from the MeasureDataDevice abstract class.
- 7. Test the classes by using the test harness.

### Task 1: Open the starter project

- Open the Module8 solution in the E:\Labfiles\Lab 8\Ex3\Starter folder. This solution contains the completed interface from Exercise 2 and skeleton code for Exercise 3.

### Task 2: Create the MeasureMassDevice class

- 1. In Visual Studio, review the task list.
- 2. Open the MeasureMassDevice.cs file.
- 3. Replace the TODO comment with a public class named MeasureMassDevice.
- 4. Modify the MeasureMassDevice class declaration to implement the IMeasuringDevice interface.
- 5. Use the Implement Interface Wizard to generate method stubs for each of the methods in the IMeasuringDevice interface.
- 6. Bring the DeviceControl namespace into scope.

The MeasuringDevice project already contains a reference to the DeviceController project. This project implements the DeviceController type, which provides access to the measuring device emulator.

- 7. After the method stubs that Visual Studio added, add the fields shown in the following table.

| Name | Type | Accessor |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 8. Modify the measurementType field to make it constant and initialize it to Device.Type.MASS.
- 9. Locate the StartCollecting method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add code to instantiate the controller field by using the static StartDevice method of the DeviceController class. Pass the measurementType field as the parameter to the StartDevice method.
- 10. Add code to call the GetMeasurements method. This method takes no parameters and does not return a value. You will add the GetMeasurements method in the next step.

- 11. Add the GetMeasurements method to the class, as shown in the following code example.

Note: A code snippet is available, called Mod8GetMeasurementsMethod, that you can use to add this method.

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
        int x = 0;
        Random timer = new Random();
        while (controller != null)
        {
            System.Threading.Thread.Sleep(timer.Next(1000, 5000));
            dataCaptured[x] = controller != null ?
            controller.TakeMeasurement() : dataCaptured[x];
            mostRecentMeasure = dataCaptured[x];

            x++;
            if (x == 10)
            {
                x = 0;
            }
        }
    });
}
```

This is the same method that you defined for the MeasureLengthDevice class.

- 12. Locate the StopCollecting method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add a conditional code block that only runs if the controller object is not null.

- 13. In the conditional code block, add code to call the StopDevice method of the controller object, and then set the controller field to null.

- 14. Locate the GetRawData method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add code to return the dataCaptured array.

- 15. Locate the MetricValue method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add code to check the current units and, if they are metric, return the value from the mostRecentMeasure field. If the current units are imperial, return the result of multiplying the mostRecentMeasure field by 0.4536.

- 16. Locate the ImperialValue method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add code to check the current units and, if they are imperial, return the value from the mostRecentMeasure field. If the current units are metric, return the result of multiplying the mostRecentMeasure field by 2.046.

- 17. Add to the class a constructor that takes a Units parameter and sets the unitsToUse field to the value specified by this parameter.

- 18. Build the solution and correct any errors.

### Task 3: Update the test harness

The test harness application in this lab is a modified version of the WPF application that you used in Exercise 2. It is designed to test the functionality of the MeasureLengthDevice and MeasureMassDevice classes. It does not include any exception handling to ensure that it does not hide any exceptions thrown by the class that you have developed.

- 1. In Visual Studio, review the task list.

- 2. Open the MainWindow.xaml.cs file by using the first TODO: Instantiate the device field by using the new MeasureMassDevice class item in the task list.

- 3. In the createInstance_Click method, replace both TODO comments with code to instantiate the device field to an instance of the MeasureMassDevice class. You must use the appropriate member of the Units enumeration as the parameter for the MeasureMassDevice constructor.

- 4. Build the solution and correct any errors.

### Task 4: Test the MeasureMassDevice class by using the test harness

- 1. Set the Exercise3TestHarness project to be the default startup project.

- 2. Start the Exercise3TestHarness application.

- 3. Choose Imperial, choose Mass Device, and then click Create Instance. This button runs the code that you added to instantiate the device field that uses imperial measurements.

- 4. Click Start Collecting. This button runs the StartCollecting method of the MeasureMassDevice object.

- 5. Wait for 10 seconds to ensure that the emulated device has generated some values before you perform the following steps.

- 6. Click Get Metric Value and Get Imperial Value. You should see the metric and imperial value of the most recently generated measurement.

- 7. Click Get Raw Data, and then verify that the imperial value that the previous step displayed is listed in the raw data values. (The value can appear at any point in the list).

- 8. Click Stop Collecting

- 9. Choose Metric, and then click Create Instance. This action creates a new instance of the device emulator that uses metric measurements.

- 10. Click Start Collecting. This button starts the new device object.

- 11. Wait for 10 seconds.

- 12. Click Get Metric Value and Get Imperial Value to display the metric and imperial value of the latest measurement that the device has taken.

- 13. Click Get Raw Data, and then verify that the metric value that the previous step displayed is listed in the raw data values. (The value can appear at any point in the list).

- 14. Click Stop Collecting

- 15. Close the Exercise 3 Test Harness window.

### Task 5: Create the MeasureDataDevice abstract class

You have developed two classes, MeasureLengthDevice and MeasureMassDevice. Much of the functionality of these classes is common to both. This code duplication is unnecessary and risks introducing bugs. To reduce the code that is required and the risk of introducing bugs, you will create an abstract class that will contain the common functionality.

- 1. Open the MeasureDataDevice.cs file.

- 2. Remove the TODO comment and add an abstract class named MeasureDataDevice.

- 3. Modify the MeasureDataDevice class declaration to implement the IMeasuringDevice interface.
