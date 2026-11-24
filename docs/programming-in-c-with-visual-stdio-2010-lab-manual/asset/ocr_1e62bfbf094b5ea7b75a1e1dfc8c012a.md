interface, rather than editing the existing interface to ensure compatibility with existing code.

+   1. In Visual Studio, review the task list.
+   2. Open the ILoggingMeasuringDevice.cs file.
+   3. Remove the TODO comment and declare an interface named ILoggingMeasuringDevice. The interface must be accessible from code in different assemblies.
+   4. Modify the interface to inherit from the IMeasuringDevice interface.
+   5. Add a method named GetLoggingFile that returns a string value to the interface. The method should take no parameters. The purpose of this method is to return the file name of the logging file used by the device. Add an XML comment that summarizes the purpose of the method.
+   6. Build the solution and correct any errors.

# Task 3: Modify the MeasureDataDevice class to implement the ILoggingMeasuringDevice interface

In this task, you will modify the existing MeasureDataDevice class to implement the ILoggingMeasuringDevice interface. You will add code to enable logging and modify existing methods to use the logging functionality.

+   1. Open the MeasureDataDevice.cs file.
+   2. Remove the comment TODO: Modify this class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface above the MeasureDataDevice class. Modify the MeasureDataDevice class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface.
+   3. In the task list, locate the comment TODO: Add fields necessary to support logging. Double-click this item to go to the relevant line in the MeasureDataDevice.cs file.
+   4. Remove the TODO comment and add a string field named loggingFileName. This field must be accessible to classes that inherit from this class. This field will store the file name and path for the log file.
+   5. Add a TextWriter field named loggingFileWriter. This field should only be accessible to code in this class. You will use this object to write to a file.