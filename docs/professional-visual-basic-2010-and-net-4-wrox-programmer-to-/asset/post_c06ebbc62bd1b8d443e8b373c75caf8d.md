
## CUSTOM COMMANDS

Some services need additional operations besides starting and stopping. For example, for the FileWatcherService, you might want to support multiple file extensions, using a different FileSystemWatcher component for each.

With most components, you would implement such functionality through a public interface. That is, you would put public properties and methods on the component. However, you cannot do this with a Windows Service because it has no public interface that you can access from outside the service.

To deal with this need, the interface for a Windows Service contains a special event called OnCustomCommand. The event arguments include a numeric code that can serve as a command sent to the Windows Service. The code can be any number in the range 128 to 255. (The numbers under 128 are reserved for use by the operating system.)

To fire the event and send a custom command to a service, the ExecuteCommand method of the ServiceController is used. The ExecuteCommand method takes the numeric code that needs to be sent to the service as a parameter. When this method is accessed, the ServiceController class tells the Service Control Manager to fire the OnCustomCommand event in the service, and to pass it the numeric code.

The next example demonstrates this process in action. Suppose you want to be able to change the file filter being used for the FileWatcherService. You cannot directly send the filter that you want, but you can pick various values of the filter, and associate a custom command numeric code with each.

For example, assume you want to be able to set filters of *.txt, *.dat, or *.doc. You could set up the following correspondence:

| CUSTOM COMMAND NUMERIC CODE | FILTER FOR FILESYSTEMWATCHER |
|-----------------------------|------------------------------|
| 201                         | *.txt                        |
| 203                         | *.docx                       |
| 210                         | *.dat                        |

The correspondences in the table are completely arbitrary. You could use any codes between 128 and 255 to associate with the filters. These were chosen because they are easy to remember.

First, you need to change the FileWatcherService service so that it is able to accept the custom commands for the beep interval. To do that, first make sure the FileWatcherService service is uninstalled from any previous installs. Then open the Visual Studio 2010 project for the FileWatcherService service.

Create an OnCustomCommand event in the service: Open the code window for FileWatcherService.vb and type **Protected Overrides OnCustomCommand**. By this point, IntelliSense will kick in and you can press the Tab key to autocomplete the shell event. Notice how this only accepts a single Integer as a parameter:

```
Protected Overrides Sub OnCustomCommand(ByVal command As Integer)
    MyBase.OnCustomCommand(command)
End Sub
```

In the OnCustomCommand event handler, replace the single line that was generated automatically (the one beginning with MyBase) with the following code:

```
Select Case command
    Case 201
        FileSystemWatcher1.Filter = "*.txt"
    Case 203
        FileSystemWatcher1.Filter = "*.docx"
    Case 210
        FileSystemWatcher1.Filter = "*.dat"
End Select
```

Build the FileWatcherService service, reinstall it, and start it.

Now you can enhance the FileWatcherPanel application created earlier to set the filter. To enable users to select the file filter, you will use radio buttons. On the FileWatcherPanel program Form1 (which currently contains three buttons), place three radio buttons. Set their text labels as follows:

```
RadioButton1 - TXT files
RadioButton2 - DOCX files
RadioButton3 - DAT files
```

Place a button directly under these option buttons. Name it btnSetFilter and set its text to Set Filter. In the click event for this button, place the following code:

```
Dim mFilterCommand As Integer = 201
If RadioButton1.Checked Then
    mFilterCommand = 201
End If
If RadioButton2.Checked Then
    mFilterCommand = 203
End If
If RadioButton3.Checked Then
    mFilterCommand = 210
End If
myController.ExecuteCommand(mFilterCommand)
```

At this point, Form1 should look something like the screen shown in Figure 30-5.

![](img/855329d412afe94041d9d66af91073f1_1041_0.png)

## PASSING STRINGS TO A SERVICE

Because the OnCustomCommand event only takes numeric codes as input parameters, you cannot directly pass strings to the service. For example, if you wanted to reconfigure a directory name for a service, you could not just send the directory name over. Instead, it would be necessary to place the information to be passed to the service in a file in some known location on disk. Then a custom command for the service could instruct it to look at the standard file location and read the information in the file. What the service did with the contents of the file would, of course, be customized for the service.

## DEBUGGING THE SERVICE

Because a service must be run from within the context of the Service Control Manager, rather than from within Visual Studio 2010, debugging a service is not as straightforward as debugging other Visual Studio 2010 application types. To debug a service, you must start the service and then attach a debugger to the process in which it is running. You can then debug the application using all of the standard debugging functionality of Visual Studio 2010.

> Don't attach to a process unless you know what the process is and understand the consequences of attaching to and possibly killing that process.

To avoid going through this extra effort, you may want to test most of the code in your service in a standard Windows Forms application. This test-bed application can have the same components (FileSystemWatchers, EventLogs, Timers, and so on) as the Windows Service, and thus will be able to run the same logic in events. Once you have checked out the logic in this context, you can just copy and paste it into a Windows Service application.

However, sometimes the service itself needs to be debugged directly, so it is important to understand how to attach to the service's process and do direct debugging. You can only debug a service when it is running. When you attach the debugger to the service, you are interrupting it. The service is suspended for a short period while you attach to it. It is also interrupted when you place breakpoints and step through your code.

Attaching to the service's process enables you to debug most, but not all, of the service's code. For instance, because the service has already been started, you cannot debug the code in the service's OnStart method this way, or the code in the Main method that is used to load the service. To debug the OnStart event or any of the Visual Studio 2010 designer code, you have to add a dummy service and start that service first. In the dummy service, you would create an instance of the service that you want to debug. You can place some code in a Timer object and create the new instance of the object that you want to debug after 30 seconds or so. Allow enough time to attach to the debugger before the new instance is created. Meanwhile, place breakpoints in your startup code to debug those events, if desired.

Follow these steps to debug a service:

- 1. Install the service.
- 2. Start the service, either from the Service Control Manager or from code.
- 3. In Visual Studio 2010, load the solution for the service. Then select Attach to Process from the Debug menu. The Attach to Process dialog appears (see Figure 30-6).

![](img/855329d412afe94041d9d66af91073f1_1042_0.png)

FIGURE 30-6

- 4. For a Windows Service, the desired process to attach to is not a foreground process; be sure to enable the check boxes next to the “Show processes from all users” and “Show processes in all sessions” options.
