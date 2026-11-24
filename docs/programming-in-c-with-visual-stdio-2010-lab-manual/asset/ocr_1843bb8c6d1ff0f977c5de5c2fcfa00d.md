+   - LoggingFileName: A read/write string property that exposes the loggingFileName field.

You will leave the existing methods in the IMeasuringDevice interface intact, because the updated software has to support older applications that still use these methods.

You will modify the MeasureDataDevice abstract class from the previous lab and implement the properties. The property set accessor for the LoggingFileName property will close the existing logging file (if it is open) and then open a new file with the specified name. The remaining properties will simply return the value of the underlying field. You will test the new functionality by using the MeasureMassDevice class.

# Exercise 1: Defining Properties in an Interface

# Scenario

In this exercise, you will define an interface called IMeasuringDeviceWithProperties with the following public properties:

+   - UnitsToUse. This read-only property will return the units used by the emulated device.
+   - DataCaptured. This read-only property will return a copy of all of the recent data that the measuring device has captured.
+   - MostRecentMeasure. This read-only property will return the most recent measurement taken by the device.
+   - LoggingFileName. This read/write property will return and update the name of the logging file used by the device.

The IMeasuringDeviceWithProperties interface will inherit from the IMeasuringDevice interface; classes that implement the new interface will always be required to implement the IMeasuringDevice interface.

The main tasks for this exercise are as follows:

+   1. Open the starter project.
+   2. Add properties to the IMeasuringDeviceWithProperties interface.