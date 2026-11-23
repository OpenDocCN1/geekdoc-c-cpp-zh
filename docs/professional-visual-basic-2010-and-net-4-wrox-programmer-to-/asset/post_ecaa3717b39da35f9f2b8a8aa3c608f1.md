
## The NotifyFilter Property

For this example, you only want to monitor when a file is freshly created or the last modified value of a file has changed. To do this, set the NotifyFilter property to FileName, LastWrite. Note that you can specify multiple changes to monitor by including a comma-separated list. Even though the property has a drop-down, you’ll need to type in the value to get both parts of it.

You could also watch for other changes such as attributes, security, size, and directory name changes as well, just by including those options as part of the NotifyFilter property.

## The Filter Property

The types of files that you will look for are text files, so set the Filter property to *.txt. Note that if you were going to watch for all file types, then the value of the Filter property would be set to *.* (which is the default).

## The IncludeSubdirectories Property

If you wanted to watch subdirectories, you would set the IncludeSubdirectories property to True. This example leaves it as False, which is the default value. Figure 30-2 shows how the properties should be set.

## Adding FileSystemWatcher Code to OnStart and OnStop

Now that some properties are set, let’s add some code to the OnStart event for FileSystemService.vb. You want to start the FileSystemWatcher1 component so it will start triggering events when files are created or copied into the directory you are monitoring, so set the EnableRaisingEvents property to True:

![](img/855329d412afe94041d9d66af91073f1_1033_0.png)

FIGURE 30-2

```
Protected Overrides Sub OnStart(ByVal args() As String)
    ' Add code here to start your service. This method should set things
    ' in motion so your service can do its work.
    ' Start monitoring for files
    FileSystemWatcher1.EnableRaisingEvents = True
End Sub
```

Code snippet from FileWatcherService

After the file monitoring properties are initialized, you are ready to start the monitoring. When the service stops, you need to stop the file monitoring process. Add the following code to the OnStop event:

```
Protected Overrides Sub OnStop()
    ' Add code here to perform any tear-down necessary to stop your service.
    ' Stop monitoring for files
    FileSystemWatcher1.EnableRaisingEvents = False
End Sub
```

Code snippet from FileWatcherService

## The EventLog Component

Now you are ready to place an EventLog component in the service to facilitate the logging of events. Event logs are available under the Windows operating system, and were discussed in Chapter 6. As with many other system-level features, the use of Event Logs is simplified in .NET because a .NET Framework base class does most of the work for you.

Depending on your system's configuration and installed software, there should be several Event Logs on the system. Normally, your applications should only write to the Application Log. A property of a log entry called Source identifies the application writing the message. This property does not have to share the same name as the executable of the application, but it is often given that name to make it easy to identify the source of the message.

You can look at the events in the Event Log by using the Event Viewer. Select Control Panel ♦ Administrative Tools ♦ Event Viewer on Windows 2000; Start ♦ All Programs ♦ Administrative Tools ♦ Event Viewer on Windows XP; and Start ♦ Control Panel ♦ System and Maintenance ♦ Administrative Tools ♦ Event Viewer on Windows Vista and Windows 7. The example uses the Event Viewer to ensure that the service is generating events.

It was mentioned earlier in the chapter that the AutoLog property of the ServiceBase class determines whether the service automatically writes events to the Application Log. The AutoLog property instructs the service to use the Application event log to report command failures, as well as information for OnStart, OnStop, OnPause, and OnContinue events on the service. What is actually logged to the event log is an entry indicating whether the service started successfully and stopped successfully, and any errors that might have occurred.

You can turn off event log reporting by setting the AutoLog property to False in the Properties window for the service, but leave it set to True for this example. That means some events will be logged automatically (without you including any code for them). If desired, you can add some code to the service to log additional events not covered by the AutoLog property.

Drag and drop an EventLog control from the Components tab of the Toolbox onto the designer surface of FileWatcherService.vb. This control is automatically called EventLog1. Set the Log property for EventLog1 to Application, and set the Source property to FileWatcherService.

## The Created Event

Next, you will place some logic in the Created event of the FileSystemWatcher component to log when a file has been created. This event fires when a file has been placed or changed in the directory that you are monitoring. It fires because the information last modified on the file has changed.

Bring up FileSystemWatcher1.vb in the code editor. Select FileSystemWatcher1 from the left hand drop-down list and then select Created from the right hand drop-down list. The Created event will be added to your code. Add code to the Created event as follows:

```
Public Sub FileSystemWatcher1_Created(ByVal sender As Object, _
    ByVal e As System.IO.FileSystemEventArgs) _
    Handles FileSystemWatcher1.Created

    Dim sMessage As String
    sMessage = "File created in directory - file name is " + e.Name
    EventLog1.WriteEntry(sMessage)
End Sub
```

![](img/855329d412afe94041d9d66af91073f1_1034_0.png)

Notice that the event argument's object (the object named "e" in the event parameters) includes a property called Name. This property holds the name of the file that generated the event.

At this point, you could add the other events for FileSystemWatcher (Changed, Deleted, Renamed) in a similar way and create corresponding log messages for those events. To keep the example simple, you will just use the Created event in this service.

Build the service again to compile the new functionality. You are now ready to install the service and test it.

## Installing the Service

The utility for installing the service, InstallUtil.exe, must be run from a command line. InstallUtil.exe is located in the .NET utilities directory, found at C:\WINNT\Microsoft.NET\Framework\v4.0.xxxxx on Windows 2000 and NT systems, or C:\Windows\Microsoft.NET\Framework\v4.0.xxxxx on Windows XP, Windows Vista, Windows 7, Windows Server 2003, and Windows Server 2008 ("xxxxx" is a placeholder for the version number of the .NET Framework you have installed).

You'll need a command window to access this utility. It is available by choosing Microsoft Visual Studio 2010 > Visual Studio Tools > Visual Studio Command Prompt (2010). Depending on your security settings, you may wish to right-click on the link for the command window, and select Run As Administrator.

In the command window, change to the directory that contains FileWatcherService.exe. By default, when using Visual Studio 2010, you'll find this executable at C:\Users\<user>\Documents\Visual Studio 2010\Projects\FileWatcherService\FileWatcherService\obj\Debug if you are currently using a Debug configuration in Visual Studio, or in C:\Users\<user>\Documents\Visual Studio 2010\Projects\FileWatcherService\FileWatcherService\obj\Release if you are currently using the Release configuration. Once found, run the following command:

```
InstallUtil FileWatcherService.exe
```

Check the messages generated by InstallUtil.exe to ensure that installation of the service was successful. The utility generates several lines of information; if successful, the last two lines are as follows:

```
The Commit phase completed successfully.
The transactional install has completed.
```

If the preceding two lines do not appear, then you need to read all the information generated by the utility to find out why the install didn't work. Reasons might include a bad pathname for the executable, or trying to install the service when it is already installed (it must be uninstalled before it can be reinstalled; the uninstall process is described later). Also, if you did not select Run as Administrator for the command window, you may get an error relating to insufficient security privileges.

> If your service has the Account property of the ServiceProcessInstaller set to User, you will need to arrange for a user name and password during installation. The user name and password to use are passed as parameters in the InstallUtil command. The InstallContext class is then used in code inside your ServiceProcessInstaller to set the UserName and Password properties. The documentation for the InstallContext class includes an example.

## Starting the Service

Later in this chapter, you will create your own “control panel” screen to start and stop the service. For now, to test the new Windows service, you will use the Service Control Manager built into Windows to start the FileWatcherService service. It was shown previously in Figure 30-1. Open the Service Control Manager and locate the FileWatcherService service. If you already had the Service Control Manager open, you’ll need to refresh it after installing the FileWatcherService.

If the FileWatcherService service does not appear in the list, then the installation failed. Try the installation again and check the error messages. Right-click the FileWatcherService service and select the Start menu option.

To test the service, copy or create a .TXT file in the C:\TEMP directory (or any other directory you decided to use). You should be able to see a corresponding event in the event log for your machine, using the Event Viewer as described earlier.

Figure 30-3 shows the Event Viewer with several example messages created by the service. If you right-click one of the events for FileWatcherService, you will see a detail screen. Notice that the message corresponds to the event log message you constructed in the Created event of the FileSystemWatcher control in the service, as shown in Figure 30-4.
