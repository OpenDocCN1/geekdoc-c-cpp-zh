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

8. Enclose the code between the Step 5 - Insert the control rods into the reactor and Step 6 - Record the core temperature after shutting down the reactor comments in a try/catch block, which catches the SwitchDevices.RodClusterReleaseException exception. In the exception handler, print a message on a new line in the textBlock1 control (this is step 5).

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
```