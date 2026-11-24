```
// Step 7 - Record the core radiation levels after shutting down the reactor
try
{
    this.textBlock1.Text +=
        "\nStep 7: Core radiation level after shutdown: " +
        sd.GetRadiationLevel();
}
catch (SwitchDevices.CoreRadiationLevelReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 7: " + ex.Message;
}
// Step 8 - Broadcast "Shutdown Complete" message
...
```

11. Enclose the two statements after Step 8 - Broadcast "Shutdown Complete" message comments in a try/catch block, which catches the SwitchDevices.SignallingException exception. In each exception handler, print a message on a new line in the textBlock1 control (this is step 8). Your code should resemble the following code example.

```
...
// Step 8 - Broadcast "Shutdown Complete" message
try
{
    sd.SignalShutdownComplete();
    this.textBlock1.Text +=
        "\nStep 8: Broadcasting shutdown complete message";
}
catch (SwitchDevices.SignallingException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 8: " + ex.Message;
}

this.textBlock1.Text +=
    "\nText sequence complete: " +
    DateTime.Now.ToLongTimeString();
...
```

12. Build the solution and correct any errors:

+   • On the Build menu, click Build Solution.