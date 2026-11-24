+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

+   2. Open the ILoggingMeasuringDevice.cs file:

+   • In Solution Explorer, double-click ILoggingMeasuringDevice.cs.

+   3. Remove the TODO comment and declare an interface named ILoggingMeasuringDevice. The interface must be accessible from code in different assemblies.

Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    public interface ILoggingMeasuringDevice
    {
    }
}
```

+   4. Modify the interface to inherit from the IMeasuringDevice interface.

Your code should resemble the following code example.

```
public interface ILoggingMeasuringDevice : IMeasuringDevice
```

+   5. Add a method named GetLoggingFile that returns a string value to the interface. The method should take no parameters. The purpose of this method is to return the file name of the logging file used by the device. Add an XML comment that summarizes the purpose of the method.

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

+   6. Build the solution and correct any errors:

+   • On the Build menu, click Build Solution. Correct any errors.