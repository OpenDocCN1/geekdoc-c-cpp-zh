+   • In Solution Explorer, double-click IMeasuringDevice.cs.

+   2. In the MeasuringDevice namespace, declare the IMeasuringDevice interface. The IMeasuringDevice interface must be accessible to code in other assemblies.

Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    public interface IMeasuringDevice
    {
    }
}
```

+   3. Add a method named MetricValue that returns a decimal value to the interface. The method should take no parameters. Add a comment that describes the purpose of the method.

Your code should resemble the following code example.

```
namespace MeasuringDevice
{
    public interface IMeasuringDevice
    {
        /// <summary>
        /// Converts the raw data collected by the measuring device
        /// into a metric value.
        /// </summary>
        /// <returns>The latest measurement from the device converted
        /// to metric units.</returns>
        decimal MetricValue();
    }
}
```

+   4. Add a method named ImperialValue that returns a decimal value to the interface. The method should take no parameters. Add a comment that describes the purpose of the method:

+   • Add the code in the following code example to the interface.

```
/// <summary>
/// Converts the raw data collected by the measuring device into an
/// imperial value.
/// </summary>
/// <returns>The latest measurement from the device converted to
/// imperial units.</returns>
decimal ImperialValue();
```