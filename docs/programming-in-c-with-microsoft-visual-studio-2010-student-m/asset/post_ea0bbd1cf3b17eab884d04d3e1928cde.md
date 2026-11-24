
- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down box click Comments.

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

## Task 3: Modify the MeasureDataDevice class to implement the ILoggingMeasuringDevice interface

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

- 5. Add a TextWriter field named loggingFileWriter. This field should only be accessible to code in this class. You will use this object to write to a file. Your code should resemble the following code example.

```
...
protected string loggingFileName;
private TextWriter loggingFileWriter;
// TODO: Add methods to implement the ILoggingMeasuringDevice
interface.
...
```

- 6. In the task list, locate the comment TODO: Add methods to implement the ILoggingMeasuringDevice interface. Double-click this comment to go to the relevant line in the MeasureDataDevice.cs file.

- 7. Remove the TODO comment and add the GetLoggingFile method defined in the ILoggingMeasuringDevice interface. The method should take no parameters and return the value in the loggingFileName field. Your code should resemble the following code example.

```
...
private TextWriter loggingFileWriter;
public string GetLoggingFile()
{
    return loggingFileName;
}
...
```

- 8. In the task list, locate the comment TODO: Add code to open a logging file and write an initial entry. Double-click this comment to go to the relevant line in the MeasureDataDevice.cs file.

- 9. Remove the TODO comment and add the following code to instantiate the loggingFileWriter field. You can either type this code manually, or you can use the Mod9InstantiateLoggingFileWriter code snippet.

```
// New code to check the logging file is not already open.
// If it is already open then write a log message.
// If not, open the logging file.
if (loggingFileWriter == null)
{
    // Check if the logging file exists - if not create it.
    if (File.Exists(loggingFileName))
    {
        loggingFileWriter = File.CreateText(loggingFileName);
        loggingFileWriter.WriteLine
        ("Log file status checked - Created");
        loggingFileWriter.WriteLine("Collecting Started");
    }
    else
    {
        loggingFileWriter = new StreamWriter(loggingFileName);
        loggingFileWriter.WriteLine
        ("Log file status checked - Opened");
        loggingFileWriter.WriteLine("Collecting Started");
    }
}
else
{
    loggingFileWriter.WriteLine
    ("Log file status checked - Already open");
    loggingFileWriter.WriteLine("Collecting Started");
}
```

The code checks whether the loggingFileWriter object has already been instantiated. If it has not, the code instantiates it by checking whether the file specified by the loggingFileName field already exists. If the file exists, the code opens the file; if it does not, the code creates a new file:

- To use the code snippet, delete the TODO comment, type Mod9InstantiateLoggingFileWriter and then press the TAB key.

- 10. In the task list, locate the comment TODO: Add code to write a message to the log file. Double-click this comment to go to the relevant line in the MeasureDataDevice.cs file.

- 11. Remove the TODO comment and add code to write a message to the log file. Your code should check that the loggingFileWriter object is instantiated before writing the message.

Your code should resemble the following code example.

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }

    // New code to write to the log.
    if (loggingFileWriter != null)
    {
        loggingFileWriter.WriteLine("Collecting Stopped.");
    }
}
```

- 12. In the task list, locate the comment TODO: Add code to log each time a measurement is taken. Double-click this comment to go to the relevant line in the MeasureDataDevice.cs file.

- 13. Remove the TODO comment and add code to write a message to the log file. Your code should check that the loggingFileWriter object is instantiated before writing the message.

Your code should resemble the following code example.

```
while (controller != null)
{
    System.Threading.Thread.Sleep(timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
        controller.TakeMeasurement() : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];
    if (loggingFileWriter != null)
    {
        loggingFileWriter.WriteLine
        ("Measurement Taken: {0}", mostRecentMeasure.ToString());
    }
    x++;
    if (x == 10)
    {
        x = 0;
    }
}
```

- 14. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

## Task 4: Modify the MeasureDataDevice class to implement the IDisposable interface

In this task, you will modify the existing MeasureDataDevice class to implement the IDisposable interface. You will add code to ensure that the TextWriter object that writes messages to the log file is properly closed when an instance of the MeasureDataDevice class is disposed of.

- 1. At the top of the MeasureDataDevice class, remove the comment TODO: Modify this class to implement the IDisposable interface, and then modify the MeasureDataDevice class to implement the IDisposable interface in addition to the ILoggingMeasuringDevice interface.

Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    public abstract class MeasureDataDevice
        : ILoggingMeasuringDevice, IDisposable
    {
        ...
    }
}
```

- 2. Use the Implement Interface Wizard to generate method stubs for each of the methods in the IDisposable interface:
  - Right-click IDisposable, point to Implement Interface, and then click Implement Interface.

- 3. Move to the end of the MeasureDataDevice class. After the Dispose method added by the Implement Interface Wizard, add an overloaded virtual void Dispose method that implements the dispose pattern. This method should take a Boolean parameter called disposing and perform the following tasks:

  - a. Check that the disposing parameter is set to true. If it is not, finish without disposing of anything.

  - b. If the loggingFileWriter object is not null, write the message “Object disposed” to the logging file, flush the contents of the loggingFileWriter object, close it, and set the loggingFileWriter variable to null.

Your code should resemble the following code example.
