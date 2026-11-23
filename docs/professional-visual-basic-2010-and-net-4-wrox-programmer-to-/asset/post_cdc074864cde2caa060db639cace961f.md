
![](img/855329d412afe94041d9d66af91073f1_1036_0.png)

FIGURE 30-3

## Uninstalling the Service

Uninstalling the service is very similar to installing it. The service must be in a stopped state before it can be uninstalled, but the uninstall operation will attempt to stop the service if it is running. The uninstall operation is done from a command window after the install program, and the command used is the same as the one for installation, except that the option /u is included just before the name of the service. Remember that you need to navigate to C:\Users\<user>\Documents\Visual Studio 2010\Projects\FileWatcherService\ FileWatcherService\obj\Debug (or the equivalent Release directory, depending on your current configuration) to run this command:

![](img/855329d412afe94041d9d66af91073f1_1036_1.png)

FIGURE 30-4

You can tell that the uninstall was successful if the information displayed by the utility contains the following line:

> Service FileWatcherService was successfully removed from the system.

If the uninstall is not successful, then read the rest of the information to determine why. Besides typing in the wrong pathname, another common reason for failure is trying to uninstall a service that is in a running state and could not be stopped in a timely fashion.

Once you have uninstalled FileWatcherService, it will no longer show up in the list of available services to start and stop (at least, after a refresh it won’t).

> A Windows Service must be uninstalled and reinstalled every time you make changes to it.

## COMMUNICATING WITH THE SERVICE

Up to this point, you have learned how to do the following:

- Create a Windows service using Visual Basic
- Start and stop a service by the Service Control Manager from the Control Panel
- Make a service work with a system-level function such as a FileSystemWatcher

If these procedures are sufficient to start, stop, and check on the service through the Server Explorer or the Service Control Manager, and there is no need for any other communication with the service, then this is all you have to do. However, it is often helpful to create a specialized application to manipulate your service. This application will typically be able to start and stop a service, and check on its status. The application may refer to the service by its name or its friendly name, or its description. Such an application is often referred to as a *control panel* for the service, even though it does not necessarily reside in the operating system’s Control Panel. A commonly used example of such an application is the SQL Server Service Manager, whose icon appears in the tray on the taskbar (normally in the lower-right section of the screen) if you have SQL Server installed.

Such an application needs a way to communicate with the service. The .NET Framework base class that is used for such communication is ServiceController. It is in the System.ServiceProcess namespace. You need to add a reference to System.ServiceProcess.dll (which contains this namespace) before a project can use the ServiceController class.

The ServiceController class provides an interface to the Service Control Manager, which coordinates all communication with Windows Services. However, you do not have to know anything about the Service Control Manager to use the ServiceController class. You just manipulate the properties and methods of the ServiceController class, and any necessary communication with the Service Control Manager is accomplished on your behalf behind the scenes.

Because multiple instances of ServiceController that are communicating with the same service can have timing conflicts, it is a good idea to use exactly one instance of the ServiceController class for each service you are controlling. Typically, that means using a module-level object variable to hold the reference to the active ServiceController, and instantiating the ServiceController during the initialization logic for the application. The following example uses this technique.

### The ServiceController Class

The constructor for the ServiceController requires the name of the Windows Service with which it will be communicating. This is the same name that was placed in the ServiceName property of the class that defined the service. You will see how to instantiate the ServiceController class shortly.

The ServiceController class has several members that are useful in manipulating services. Table 30-2 describes the most important methods, followed by the most important properties in Table 30-3.

### TABLE 30-2: Important ServiceController Methods

| METHOD | DESCRIPTION |
|---|---|
| Start | A method to start the service |
| Stop | A method to stop the service |
| Refresh | A method to ensure that the ServiceController object contains the latest state of the service (needed because the service might be manipulated from another program) |
| ExecuteCommand | A method used to send a custom command to the service. This method is covered later in the section “Custom Commands.” |

### TABLE 30-3: Important ServiceController Properties

| PROPERTY | DESCRIPTION |
|---|---|
| CanStop | A property indicating whether the service can be stopped |
| ServiceName | A property containing the name of the associated service |
| Status | An enumerated property that indicates whether a service is stopped, started, in the process of being started, and so on. The `toString` method on this property is useful for getting the status in a string form for text messages. The possible values of the enumeration are as follows:<br>ContinuePending — The service is attempting to continue.<br>Paused — The service is paused.<br>PausePending — The service is attempting to go into a paused state.<br>Running — The service is running.<br>StartPending — The service is starting.<br>Stopped — The service is not running.<br>StopPending — The service is stopping. |
| ServiceType | A property that indicates the type of service. The result is an enumerated value. The enumerations are as follows:<br>Win32OwnProcess — The service uses its own process (this is the default for a service created in .NET).<br>Win32ShareProcess — The service shares a process with another service (this advanced capability is not covered here).<br>Adapter, FileSystemDriver, InteractiveProcess, KernelDriver, RecognizerDriver — These are low-level service types that cannot be created with Visual Basic because the ServiceBase class does not support them. However, the value of the ServiceType property may still have these values for services created with other tools. |

## Integrating a ServiceController into the Example

To manipulate the service, you need to create a program with an appropriate user interface. For simplicity, the example presented will use Windows Forms. Here are step-by-step instructions to create the example:

- 1. Create a new Windows Forms Application program and name it FileWatcherPanel.
- 2. Add three new buttons to the blank Form1 form, with the following names and text labels:

| NAME | TEXT |
|---|---|
| btnCheckStatus | Check Status |
| btnStartService | Start Service |
| btnStopService | Stop Service |

- 3. Add a reference to the DLL that contains the ServiceController class: Select Project ➤ Add Reference. On the .NET tab, highlight the System.ServiceProcess option and click OK.
- 4. Add this line at the top of the code for Form1:

```
Imports System.ServiceProcess
```

- 5. As discussed, the project needs only one instance of the `ServiceController` class. Create a module-level object reference to a `ServiceController` class by adding the following line of code within the `Form` class:

```
Private myController As ServiceController
```

- 6. Create a Form `Load` event in `Form1`, and place the following line of code in it to instantiate the `ServiceController` class:

```
myController = New ServiceController("FileWatcherService")
```

You now have a `ServiceController` class named `myController` that you can use to manipulate the `FileWatcherService` Windows service. In the click event for `btnCheckStatus`, place the following code:

```
Dim sStatus As String
myController.Refresh()
sStatus = myController.Status.ToString
MsgBox("myController.ServiceName & " is in state: " & sStatus)
```

Code snippet from FileWatcherPanel

In the click event for `btnStartService`, place this code:

```
Try
myController.Start()
Catch ex As Exception
MsgBox("Could not start service or the service is already running")
End Try
```

Code snippet from FileWatcherPanel

In the click event for `btnStopService`, place this code:

```
If myController.CanStop Then
myController.Stop()
Else
MsgBox("Service cannot be stopped or the service is already stopped")
End If
```

Code snippet from FileWatcherPanel

Run and test the program. The service may already be running because of one of your previous tests. You may need to copy or create some text files in your watched directory to see if the service is running. If your program cannot stop or start the service, your user account may not have sufficient security privileges, so you may need to start Visual Studio 2010 with Run as Administrator.

## More about ServiceController

`ServiceController` classes can be created for *any* Windows service, not just those created in .NET. For example, you could instantiate a `ServiceController` class that was associated with the Windows Service for Internet Information Services (IIS) and use it to start, pause, and stop IIS. The code would look just like the code used earlier for the application that controlled the FileWatcherService service. The only difference is that the name of the service would need to be changed in the line that instantiates the `ServiceController` (step 6).

Keep in mind that the `ServiceController` is not communicating directly with the service. It is working through the Service Control Manager. That means the requests from the `ServiceController` to start, stop, or pause a service do not behave synchronously. As soon as the `ServiceController` has passed the request to the Services Control Manager, it continues to execute its own code without waiting for the Service Control Manager to pass on the request, or for the service to act on the request.
