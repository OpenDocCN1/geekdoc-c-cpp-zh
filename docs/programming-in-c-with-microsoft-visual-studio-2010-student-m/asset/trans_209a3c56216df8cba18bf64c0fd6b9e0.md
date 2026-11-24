

- a. 在解决方案资源管理器中，在 Failsafe 解决方案中，展开 SwitchDevice 项目。
- b. 右键单击 Switch.cs，然后单击“查看代码”。
- 2. 检查 Switch 类。

请注意，该类包含多个方法，每个方法都可能根据随机数生成的结果抛出至少一个异常。在文件底部，请注意 Switch 类可以抛出的每个自定义异常的定义。这些是非常基本的异常类，仅封装一条错误消息。

## 任务 3: 处理 Switch 类抛出的异常

SwitchTestHarness 项目包含对 SwitchDevice 类的引用，并调用 Switch 类中的每个方法来模拟轮询多个传感器和诊断设备。目前，该项目不包含异常处理，因此当发生异常时，应用程序将失败。您必须向 SwitchTestHarness 项目添加异常处理代码，以保护应用程序免受 Switch 类抛出的异常影响。

- 1. 在 Visual Studio 中打开 MainWindow.xaml.cs 文件：
- a. 在解决方案资源管理器中，展开 SwitchTestHarness 项目。
- b. 展开 MainWindow.xaml，右键单击 MainWindow.xaml.cs，然后单击“查看代码”。
- 2. 在 MainWindow 类中，找到 Button1_Click 方法。当用户单击“关闭”按钮时，此方法将运行。
- 3. 删除注释 TODO - Add exception handling，然后找到注释 Step 1 - disconnect from the Power Generator 和 Step 2 - Verify the status of the Primary Coolant System。将这些注释之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.PowerGeneratorCommsException 异常。这是 DisconnectPowerGenerator 方法可能抛出的异常。

您的代码应类似于以下代码示例。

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

- 4. 在 catch 块中，添加代码，向 textBlock1 控件追加一行新文本，内容为消息 `*** Exception in step 1.`，随后是异常的 `Message` 属性内容。`Message` 属性包含 `Switch` 对象抛出异常时指定的错误消息。

提示：要向 TextBlock 控件追加一行文本，请使用控件 Text 属性上的 += 运算符。

您的代码应类似于以下代码示例。

```
...
catch (SwitchDevices.PowerGeneratorCommsException ex)
{
    this.textBlock1.Text +=
    "\n** Exception in step 1: " + ex.Message;
}
...
```

- 5. 将注释 Step 2 - Verify the status of the Primary Coolant System 和 Step 3 - Verify the status of the Backup Coolant System 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，遵循与步骤 3 相同的模式，在 textBlock1 控件中新行打印一条消息（请注意，这是关机过程的步骤 2，而不是步骤 1）。

您的代码应类似于以下代码示例。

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

- 6. 将注释 Step 3 - Verify the status of the Backup Coolant System 和 Step 4 - Record the core temperature prior to shutting down the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 3）。

您的代码应类似于以下代码示例。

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

- 7. 将注释 Step 4 - Record the core temperature prior to shutting down the reactor 和 step 5 - Insert the control rods into the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 4）。

您的代码应类似于以下代码示例。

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

- 8. 将注释 Step 5 - Insert the control rods into the reactor 和 Step 6 - Record the core temperature after shutting down the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.RodClusterReleaseException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 5）。

您的代码应类似于以下代码示例。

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

- 9. 将注释 Step 6 - Record the core temperature after shutting down the reactor 和 Step 7 - Record the core radiation levels after shutting down the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 6）。您的代码应类似于以下代码示例。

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

- 10. 将注释 Step 7 - Record the core radiation levels after shutting down the reactor 和 Step 8 - Broadcast "Shutdown Complete" message 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoreRadiationLevelReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 7）。您的代码应类似于以下代码示例。

