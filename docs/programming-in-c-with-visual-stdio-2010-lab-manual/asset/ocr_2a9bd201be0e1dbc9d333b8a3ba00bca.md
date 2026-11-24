# Task 3: Test the properties by using the test harness

+   1. Start the Exercise3TestHarness application:
+   
+   • On the Debug menu, click Start Without Debugging.

+   2. Click Start Collecting. This action causes the application to pause for 10 seconds while some measurements data is generated and then display this data. This pause is necessary because the application waits for measurement data from the emulated device.

+   3. Using Windows Explorer, move to the E:\Labfiles\Lab 10\Lab A folder, and then verify that the default logging file, LogFile.txt, has been created:
+   
+   a. In the taskbar, click the Windows Explorer icon.
+   
+   b. In Windows Explorer, move to the E:\Labfiles\Lab 10\Lab A folder.

+   4. Return to the Exercise3TestHarness window. Wait at least a further 10 seconds to ensure that the emulated device has generated some additional values before you perform the following steps.

+   5. Change the log file to LogFile2.txt, and then click Update:
+   
+   • In the Logging File box, type LogFile2.txt, and then click Update.
+   
+   The Update button calls the code you added to set the LoggingFileName property of the device; because the device is running, and therefore logging values to the log file, the code will close the current log file and open a new one with the name you specified.

+   6. Wait at least 10 seconds to ensure that the emulated device has generated some additional values before you perform the following steps.

+   7. Using Windows Explorer, move to the E:\Labfiles\Lab 10\Lab A folder, and then verify that the new logging file, LogFile2.txt, has been created.

+   8. Return to the Exercise3TestHarness window, and then click Stop Collecting / Dispose Object.

+   9. Close the Exercise3TestHarness window.

+   10. Close Visual Studio:
+   
+   • In Visual Studio, on the File menu, click Exit.

+   11. Using Notepad, open the LogFile.txt file in the E:\Labfiles\Lab 10\Lab A folder:
+   
+   a. Click Start, point to All Programs, click Accessories, and then click Notepad.