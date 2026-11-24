```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}

public int[] GetRawData()
{
    return dataCaptured;
}

private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.LENGTH;
}
```

# Task 4: Update the test harness

The test harness application for this lab is a simple Windows® Presentation Foundation (WPF) application that is designed to test the functionality of the MeasureLengthDevice class that you have just developed. It does not include any exception handling to ensure that it does not hide any exceptions thrown by the class that you have developed.

+   1. Review the task list:

+   a. If the task list is not already visible, on the View menu, click Task List.

+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

+   2. Open the MainWindow.xaml.cs file by clicking the first TODO: Add code to instantiate the device field item in the task list. This task is located in the createInstance_Click method in the WPF window, and it runs when the user clicks the Create Instance button:

+   • In the task list, double-click the first TODO: Add code to instantiate the device field item.

+   3. In the createInstance_Click method, replace both TODO comments with code to instantiate a field called device and set it to an instance of the