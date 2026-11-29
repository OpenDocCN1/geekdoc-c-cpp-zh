```
// Test suite
machine GarageDoorMBTTestSuite() : Main where ForExploration = true,
    TestEnabled = true
{
    construct test cases
    where strategy = "ShortTests"
    for GarageDoorModel()
}
```

# 20.2.2.4 Tool Execution

With the Spec Explorer project completed as described above, the tester can explore and analyze the behavior of the model. The "Exploration Manager" screen shows the machines defined in the cord file.

From the "Explorer Manager," right-click on a machine that is "Test Enabled" to generate test cases (the code will be saved in the Unit Test project).

This is an example of unit test code automatically generated from the model:

```
#region Test Starting in S0
[Microsoft.VisualStudio.TestTools.UnitTesting.TestMethodAttribute()]
public void GarageDoorMBTTestSuiteS0() {
    this.Manager.BeginTest("GarageDoorMBTTestSuiteS0");
    this.Manager.Comment("reaching state \\S0\\");
    this.Manager.Comment("executing step \\call
    ControlDevice.ButtonPressed()\\");
    GarageDoorMBT.Implementation.GarageDoorImplementation.
    ControlDevice_ButtonPressed();
    this.Manager.Comment("reaching state \\S1\\");
    this.Manager.Comment("checking step \\return
    ControlDevice.ButtonPressed()\\");
    this.Manager.Comment("reaching state \\S10\\");
    this.Manager.Comment("executing step \\call
    ControlDevice.ButtonPressed()\\");
    GarageDoorMBT.Implementation.GarageDoorImplementation.
    ControlDevice_ButtonPressed();
    this.Manager.Comment("reaching state \\S15\\");
    this.Manager.Comment("checking step \\return
    ControlDevice.ButtonPressed()\\");
    this.Manager.Comment("reaching state \\S20\\");
    this.Manager.Comment("executing step \\call
    ControlDevice.ButtonPressed()\\");
    GarageDoorMBT.Implementation.GarageDoorImplementation.
    ControlDevice_ButtonPressed();
}
```