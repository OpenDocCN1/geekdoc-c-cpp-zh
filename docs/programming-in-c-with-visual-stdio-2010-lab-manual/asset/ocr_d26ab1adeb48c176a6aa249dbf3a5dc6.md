down the reactor comments in a try/catch block, which catches the SwitchDevices.CoolantPressureReadException and SwitchDevices.CoolantTemperatureReadException exceptions. In each exception handler, print a message on a new line in the textBlock1 control (this is step 3).

7. Enclose the code between the Step 4 - Record the core temperature prior to shutting down the reactor and Step 5 - Insert the control rods into the reactor comments in a try/catch block, which catches the SwitchDevices.CoreTemperatureReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 4).

8. Enclose the code between the Step 5 - Insert the control rods into the reactor and Step 6 - Record the core temperature after shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.RodClusterReleaseException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 5).

9. Enclose the code between the Step 6 - Record the core temperature after shutting down the reactor and Step 7 - Record the core radiation levels after shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.CoreTemperatureReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 6).

10. Enclose the code between the Step 7 - Record the core radiation levels after shutting down the reactor and Step 8 - Broadcast "Shutdown Complete" message comments in a try/catch block, which catches the SwitchDevices.CoreRadiationLevelReadException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 7).

11. Enclose the two statements after Step 8 - Broadcast "Shutdown Complete" message comments in a try/catch block, which catches the SwitchDevices.SignallingException exception. In each exception handler, print a message on a new line in the textBlock1 control (this is step 8).

12. Build the solution and correct any errors.