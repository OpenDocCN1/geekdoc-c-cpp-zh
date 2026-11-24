
value), and trigger a shutdown operation. These switching devices are used in applications in the energy industry to initiate the shutdown of nuclear reactors. Needless to say, the correct operation of these devices is essential. Fabrikam, Inc. is developing a new model of switching device, and requires you to write part of the software that controls its operation. You have been provided with the code that performs the shutdown operation. This code contains a number of steps, and they must all be run. If any step fails, the code must report the failure, but continue with the next step.

The main tasks for this exercise are as follows:

- 1. Open the Failsafe solution and run the application.
- 2. Examine the Switch class.
- 3. Handle the exceptions that the Switch class throws.
- 4. Test the application.

## Task 1: Open the Failsafe solution and run the application

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Open Visual Studio 2010.
- 3. Open the Failsafe solution in the E:\Labfiles\Lab 4\Ex1\Starter folder.
- 4. Run the Failsafe project and repeatedly click Shutdown until an exception occurs.

> Note: The Switch class is designed to randomly throw an exception, so you may not encounter an exception the first time that you click the button. Repeatedly click the Shutdown button until an exception occurs.

## Task 2: Examine the Switch class

- 1. If it is not already open, open the Switch.cs file in Visual Studio.
- 2. Examine the Switch class.

Note that the class contains several methods, each of which is capable of throwing at least one exception, dependent on the outcome of a random number generation. Toward the bottom of the file, note the definitions of each of the custom exceptions that the Switch class can throw. These are very basic exception classes that simply encapsulate an error message.

## Task 3: Handle the exceptions that the Switch class throws

The SwitchTestHarness project contains a reference to the SwitchDevice class, and invokes each method in the Switch class to simulate polling multiple sensors and diagnostic devices. Currently, the project contains no exception handling, so when an exception occurs, the application will fail. You must add exception-handling code to the SwitchTestHarness project, to protect the application from exceptions that the Switch class throws.

- 1. Open the MainWindow.xaml.cs file in Visual Studio.

- 2. In the MainWindow class, locate the Button1_Click method. This method runs when the user clicks the Shutdown button.

- 3. Remove the comment TODO - Add exception handling, and then locate the Step 1 - disconnect from the Power Generator and Step 2 - Verify the status of the Primary Coolant System comments. Enclose the code between these comments in a try/catch block that catches the SwitchDevices.PowerGeneratorCommsException exception. This is the exception that the DisconnectPowerGenerator method can throw.

- 4. In the catch block, add code to append a new line of text to the textBlock1 control with the message "*** Exception in step 1." and then the contents of the Message property of the exception. The Message property contains the error message that the Switch object specified when it threw the exception.

> Hint: To append a line of text to a TextBlock control, use the += operator on the Text property of the control.

- 5. Enclose the code between the Step 2 - Verify the status of the Primary Coolant System and Step 3 - Verify the status of the Backup Coolant System comments in a try/catch block, which catches the SwitchDevices.CoolantPressureReadException and SwitchDevices.CoolantTemperatureReadException exceptions. In each exception handler, following the same pattern as step 3, print a message on a new line in the textBlock1 control (note that this is step 2, not step 1 of the shutdown process).

- 6. Enclose the code between the Step 3 - Verify the status of the Backup Coolant System and Step 4 - Record the core temperature prior to shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.CoolantPressureReadException and SwitchDevices.CoolantTemperatureReadException exceptions. In each exception handler, print a message on a new line in the textBlock1 control (this is step 3).

- 7. Enclose the code between the Step 4 - Record the core temperature prior to shutting down the reactor and Step 5 - Insert the control rods into the reactor comments in a try/catch block, which catches the SwitchDevices.CoreTemperatureReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 4).

- 8. Enclose the code between the Step 5 - Insert the control rods into the reactor and Step 6 - Record the core temperature after shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.RodClusterReleaseException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 5).

- 9. Enclose the code between the Step 6 - Record the core temperature after shutting down the reactor and Step 7 - Record the core radiation levels after shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.CoreTemperatureReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 6).

- 10. Enclose the code between the Step 7 - Record the core radiation levels after shutting down the reactor and Step 8 - Broadcast "Shutdown Complete" message comments in a try/catch block, which catches the SwitchDevices.CoreRadiationLevelReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 7).

- 11. Enclose the two statements after Step 8 - Broadcast "Shutdown Complete" message comments in a try/catch block, which catches the SwitchDevices.SignallingException exception. In each exception handler, print a message on a new line in the textBlock1 control (this is step 8).

- 12. Build the solution and correct any errors.

## Task 4: Test the application

Run the application, and then click the **Shutdown** button. Examine the messages displayed in the MainWindow window, and verify that exceptions are now caught and reported.

> **Note:** The **Switch** class randomly generates exceptions as before, so you may not see any exception messages the first time that you click the button. Repeat the process of clicking the button and examining the output until you see exception messages appear.

## Exercise 2: Detecting an Exceptional Condition

In this exercise, you will modify a method so that it throws an **ArgumentException** exception if it is invoked with arguments that contain erroneous or invalid data.

## Scenario

One of the engineering devices that Fabrikam, Inc. produces performs several calculations that involve matrices. These matrices represent the coordinates of sets of points within the bounds of a multidimensional mesh. The device itself collects the data for these points and constructs the matrices. Then, it uses a **C#** method to multiply them together to generate a new set of data points. Under normal operations, none of the data items in any of the matrices should be negative. However, sometimes the data that the device captures contains an error–if the device detects a value that is out of range, it generates the value -1 for a data point. Unfortunately, the code that multiplies matrices together fails to detect this condition, and calculates a result that is erroneous. You have been provided with a copy of this code as a method that is embedded in a WPF application.

The main tasks for this exercise are as follows:

- 1. Open the **MatrixMultiplication** solution.
- 2. Add code to throw exceptions in the **MatrixMultiply** method.
- 3. Handle the exceptions that the **MatrixMultiply** method throws.
- 4. Implement test cases and test the application.
