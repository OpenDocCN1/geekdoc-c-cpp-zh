# TABLE 30-3: Important ServiceController Properties

| PROPERTY | DESCRIPTION |
|---|---|
| CanStop | A property indicating whether the service can be stopped |
| ServiceName | A property containing the name of the associated service |
| Status | An enumerated property that indicates whether a service is stopped, started, in the process of being started, and so on. The `toString` method on this property is useful for getting the status in a string form for text messages. The possible values of the enumeration are as follows:
ContinuePending — The service is attempting to continue.
Paused — The service is paused.
PausePending — The service is attempting to go into a paused state.
Running — The service is running.
StartPending — The service is starting.
Stopped — The service is not running.
StopPending — The service is stopping. |
| ServiceType | A property that indicates the type of service. The result is an enumerated value. The enumerations are as follows:
Win32OwnProcess — The service uses its own process (this is the default for a service created in .NET).
Win32ShareProcess — The service shares a process with another service (this advanced capability is not covered here).
Adapter, FileSystemDriver, InteractiveProcess, KernelDriver, RecognizerDriver — These are low-level service types that cannot be created with Visual Basic because the ServiceBase class does not support them. However, the value of the ServiceType property may still have these values for services created with other tools. |

# Integrating a ServiceController into the Example

To manipulate the service, you need to create a program with an appropriate user interface. For simplicity, the example presented will use Windows Forms. Here are step-by-step instructions to create the example:

+   1. Create a new Windows Forms Application program and name it FileWatcherPanel.

+   2. Add three new buttons to the blank Form1 form, with the following names and text labels:

| NAME | TEXT |
|---|---|
| btnCheckStatus | Check Status |
| btnStartService | Start Service |
| btnStopService | Stop Service |

+   3. Add a reference to the DLL that contains the ServiceController class: Select Project ➤ Add Reference. On the .NET tab, highlight the System.ServiceProcess option and click OK.

+   4. Add this line at the top of the code for Form1:

```
Imports System.ServiceProcess
```