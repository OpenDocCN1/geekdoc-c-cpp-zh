```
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
loggingFileWriter.WriteLine("Log File Changed Successfully");
}
```

The set accessor for the LoggingFileName property checks whether the log file is currently open. If the log file has not been opened, the set accessor simply updates the local field. However, if the log file has been opened, the accessor closes the current log file and opens a new log file with the new file name in addition to updating the local field.

+   12. Build the solution and correct any errors.

# Exercise 3: Using Properties Exposed by a Class

# Scenario

In this exercise, you will use a test harness application to test the functionality of the MeasureDataDevice class you developed in the previous exercise.

The main tasks for this exercise are as follows:

+   1. Add the test harness to the solution.
+   2. Update the test harness.
+   3. Test the properties by using the test harness.

# Task 1: Add the test harness to the solution

The test harness application for this lab is a simple Windows® Presentation Foundation (WPF) application that is designed to test the functionality of the MeasureDataDevice class that you have just modified. It does not include any exception handling to ensure that it does not hide any exceptions thrown by the class that you have developed.