
- a. In Solution Explorer, in the Failsafe solution, expand the SwitchDevice project.
- b. Right-click Switch.cs, and then click View Code.
- 2. Examine the Switch class.

Note that the class contains several methods, each of which is capable of throwing at least one exception, dependent on the outcome of a random number generation. Toward the bottom of the file, note the definitions of each of the custom exceptions that the Switch class can throw. These are very basic exception classes that simply encapsulate an error message.

## Task 3: Handle the exceptions that the Switch class throws

The SwitchTestHarness project contains a reference to the SwitchDevice class, and invokes each method in the Switch class to simulate polling multiple sensors and diagnostic devices. Currently, the project contains no exception handling, so when an exception occurs, the application will fail. You must add exception-handling code to the SwitchTestHarness project, to protect the application from exceptions that the Switch class throws.

- 1. Open the MainWindow.xaml.cs file in Visual Studio:
- a. In Solution Explorer, expand the SwitchTestHarness project.
- b. Expand MainWindow.xaml, right-click MainWindow.xaml.cs, and then click View Code.
- 2. In the MainWindow class, locate the Button1_Click method. This method runs when the user clicks the Shutdown button.
- 3. Remove the comment TODO - Add exception handling, and then locate the Step 1 - disconnect from the Power Generator and Step 2 - Verify the status of the Primary Coolant System comments. Enclose the code between these comments in a try/catch block that catches the SwitchDevices.PowerGeneratorCommsException exception. This is the exception that the DisconnectPowerGenerator method can throw.

Your code should resemble the following code example.

```
/// Step 1 - disconnect from the Power Generator
try
{
    if (sd.DisconnectPowerGenerator() ==
    SwitchDevices.SuccessFailureResult.Fail)
{
    this.textBlock1.Text +=
    "\nStep 1: Failed to disconnect power generation system";
}
else
{
    this.textBlock1.Text +=
    "\nStep 1: Successfully disconnected power generation system";
}
}
catch (SwitchDevices.PowerGeneratorCommsException ex)
{
// Step 2 - Verify the status of the Primary Coolant System
...
```

- 4. In the catch block, add code to append a new line of text to the textBlock1 control with the message `*** Exception in step 1.` and then the contents of the `Message` property of the exception. The `Message` property contains the error message that the `Switch` object specified when it threw the exception.

Hint: To append a line of text to a TextBlock control, use the += operator on the Text property of the control.

Your code should resemble the following code example.

```
...
catch (SwitchDevices.PowerGeneratorCommsException ex)
{
    this.textBlock1.Text +=
    "\n** Exception in step 1: " + ex.Message;
}
...
```

- 5. Enclose the code between the Step 2 - Verify the status of the Primary Coolant System and Step 3 - Verify the status of the Backup Coolant System comments in a try/catch block, which catches the SwitchDevices.CoolantPressureReadException and SwitchDevices.CoolantTemperatureReadException exceptions. In each exception handler, following the same pattern as step 3, print a message on a new line in the textBlock1 control (note that this is step 2, not step 1 of the shutdown process).

Your code should resemble the following code example.

```
...
// Step 2 - Verify the status of the Primary Coolant System
try
{
    switch (sd.VerifyPrimaryCoolantSystem())
    {
        case SwitchDevices.CoolantSystemStatus.OK:
            this.textBlock1.Text =
                "\nStep 2: Primary coolant system OK";
            break;
        case SwitchDevices.CoolantSystemStatus.Check:
            this.textBlock1.Text +=
                "\nStep 2: Primary coolant system requires manual check";
            break;
        case SwitchDevices.CoolantSystemStatus.Fail:
            this.textBlock1.Text +=
                "\nStep 2: Problem reported with primary coolant system";
            break;
    }
}
catch (SwitchDevices.CoolantPressureReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 2: " + ex.Message;
}
catch (SwitchDevices.CoolantTemperatureReadException ex)
{
    this.textBlock1.Text
        += "\n** Exception in step 2: " + ex.Message;
}
// Step 3 - Verify the status of the Backup Coolant System
...
```

- 6. Enclose the code between the Step 3 - Verify the status of the Backup Coolant System and Step 4 - Record the core temperature prior to shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.CoolantPressureReadException and SwitchDevices.CoolantTemperatureReadException exceptions. In each exception handler, print a message on a new line in the textBlock1 control (this is step 3).

Your code should resemble the following code example.

```
```
// Step 3 - Verify the status of the Backup Coolant System
try
{
    switch (sd.VerifyBackupCoolantSystem())
    {
        case SwitchDevices.CoolantSystemStatus.OK:
            this.textBlock1.Text +=
                "\nStep 3: Backup coolant system OK";
            break;
        case SwitchDevices.CoolantSystemStatus.Check:
            this.textBlock1.Text +=
                "\nStep 3: Backup coolant system requires manual check";
            break;
        case SwitchDevices.CoolantSystemStatus.Fail:
            this.textBlock1.Text +=
                "\nStep 3: Backup reported with primary coolant system";
            break;
    }
}
catch (SwitchDevices.CoolantPressureReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 3: " + ex.Message;
}
catch (SwitchDevices.CoolantTemperatureReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 3: " + ex.Message;
}

// Step 4 - Record the core temperature prior to shutting down the reactor
...
```
```

- 7. Enclose the code between the Step 4 - Record the core temperature prior to shutting down the reactor and step 5 - Insert the control rods into the reactor comments in a try / catch block, which catches the SwitchDevices.CoreTemperatureReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 4).

Your code should resemble the following code example.

```
...
// Step 4 - Record the core temperature prior to shutting down the reactor
try
{
    this.textBlock1.Text +=
        "\nStep 4: Core temperature before shutdown: " +
        sd.GetCoreTemperature();
}
catch (SwitchDevices.CoreTemperatureReadException ex)
{
    this.textBlock1.Text +=
        "\n*** Exception in step 4: " + ex.Message;
}
// Step 5 - Insert the control rods into the reactor
...
```

- 8. Enclose the code between the Step 5 - Insert the control rods into the reactor and Step 6 - Record the core temperature after shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.RodClusterReleaseException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 5).

Your code should resemble the following code example.

```
...
// Step 5 - Insert the control rods into the reactor
try
{
    if (sd.InsertRodCluster() ==
        SwitchDevices.SuccessFailureResult.Success)
    {
        this.textBlock1.Text +=
            "\nStep 5: Control rods successfully inserted";
    }
    else
    {
        this.textBlock1.Text +=
            "\nStep 5: Control rod insertion failed";
    }
}
catch (SwitchDevices.RodClusterReleaseException ex)
{
    this.textBlock1.Text
    += "\n*** Exception in step 5: " + ex.Message;
}
// Step 6 - Record the core temperature after shutting down the reactor
...
```

- 9. Enclose the code between the Step 6 - Record the core temperature after shutting down the reactor and Step 7 - Record the core radiation levels after shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.CoreTemperatureReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 6). Your code should resemble the following code example.

```
...
// Step 6 - Record the core temperature after shutting down the reactor
try
{
    this.textBlock1.Text +=
    "\nStep 6: Core temperature after shutdown: " +
    sd.GetCoreTemperature();
}
catch (SwitchDevices.CoreTemperatureReadException ex)
{
    this.textBlock1.Text +=
    "\n*** Exception in step 6: " + ex.Message;
}
// Step 7 - Record the core radiation levels after shutting down the reactor
...
```

- 10. Enclose the code between the Step 7 - Record the core radiation levels after shutting down the reactor and Step 8 - Broadcast "Shutdown Complete" message comments in a try/catch block, which catches the SwitchDevices.CoreRadiationLevelReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 7). Your code should resemble the following code example.
