
</switches>
<sharedDiagnostics>
    <add name="EventLog"
         type="System.Diagnostics.EventLogTraceListener"
         initializeData="MyJvnEventWriter" />
</sharedDiagnostics>
</system.diagnostics>
</configuration>

Code snippet from app.config.txt

Once the configuration file is in place, you can record entries to the Application Event Log, as shown in the following simple example:

```
Private Sub Form1_Load(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles MyBase.Load
    My.Application.Log.WriteEntry("Entered Form1_Load", _
        TraceEventType.Information, 1)
End Sub
```

Code snippet from Form1.vb

You could also just as easily use the WriteExceptionEntry method in addition to the WriteEntry method. After running this application and looking in the Event Viewer, you will see the event shown in Figure 4-16.

![](img/855329d412afe94041d9d66af91073f1_288_0.png)

FIGURE 4-16

The previous example shows how to write to the Application Event Log when working with the objects that write to the event logs. In addition to the Application Event log, there is also a Security Event Log and a System Event Log. Note that when using these objects, it is impossible to write to the Security Event Log, and it is only possible to write to the System Event Log if the application is running under the Local System or the Administrator accounts.

In addition to writing to the Application Event Log, you can just as easily write to a text file. As with writing to the Application Event Log, writing to a text file also means that you need to make changes to the app.config file:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.diagnostics>
<sources>
    <source name="DefaultSource" switchName="DefaultSwitch">
        <listeners>
            <add name="EventLog" />
            <add name="FileLog" />
        </listeners>
    </source>
</sources>
<switches>
    <add name="DefaultSwitch" value="Information" />
</switches>
<sharedListeners>
    <add name="EventLog"
         type="System.Diagnostics.EventLogTraceListener"
         initializeData="MyJvnEventWriter" />
    <add name="FileLog"
         type="Microsoft.VisualBasic.Logging.FileLogTraceListener,
         Microsoft.VisualBasic, Version=8.0.0.0, Culture=neutral,
         PublicKeyToken=b03f5f7f11d50a3a, processorArchitecture=MSIL"
<add name="FileLogWriter"/>
</system.diagnostics>
</configuration>
```

Code snippet from app.config writing to file.txt

Now with this app.config file in place, you simply need to run the same WriteEntry method as before.
This time, however, in addition to writing to the Application Event Log, the information is also written to a
new text file. You can find the text file at C:\Documents and Settings\[username]\Application Data\
[AssemblyCompany]\[AssemblyProduct]\[Version]. For instance, in my example, the log file was found
at C:\Documents and Settings\Administrator\Application Data\Wrox\Log Writer\1.2.0.0. In
the .log file found, you will see a line such as the following:

DefaultSource Information 1 Entered Form_Load

By default, it is separated by tabs, but you can change the delimiter yourself by adding a delimiter attribute
to the FileLog section in the app.config file:

```
<add name="FileLog"
    type="Microsoft.VisualBasic.Logging.FileLogTraceListener,
    Microsoft.VisualBasic, Version=8.0.0.0, Culture=neutral,
    PublicKeyToken=b03f5f7f11d50a3a, processorArchitecture=MSIL"
    initializeData="FileLogWriter" delimiter="*" />
```

In addition to writing to Event Logs and text files, you can also write to XML files, console applications,
and more.

## My.Computer

The My.Computer namespace can be used to work with the parameters and details of the computer in
which the application is running. Table 4-3 details the objects contained in this namespace.

### TABLE 4-3: My.Computer Objects

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| Audio | This object enables you to work with audio files from your application. This includes starting, stopping, and looping audio files. |
| Clipboard | This object enables you to read and write to the clipboard. |
| Clock | This enables access to the system clock to get at GMT and the local time of the computer running the application. You can also get at the tick count, which is the number of milliseconds that have elapsed since the computer was started. |
| FileSystem | This object provides a large collection of properties and methods that enable programmatic access to drives, folders, and files. This includes the ability to read, write, and delete items in the file system. |
| Info | This provides access to the computer's details, such as amount of memory, the operating system type, which assemblies are loaded, and the name of the computer itself. |
| Keyboard | This object provides information about which keyboard keys are pressed by the end user. Also included is a single method, SendKeys, which enables you to send the pressed keys to the active form. |
| Mouse | This provides a handful of properties that enable detection of the type of mouse installed, including details such as whether the left and right mouse buttons have been swapped, whether a mouse wheel exists, and how much to scroll when the user uses the wheel. |
| Name | This is a read-only property that provides access to the name of the computer. |
| Network | This object provides a single property and some methods that enable you to interact with the network to which the computer running the application is connected. With this object, you can use the IsAvailable property to first verify that the computer is connected to a network. If so, then the Network object enables you to upload and download files, and ping the network. |
| Ports | This object can provide notification when ports are available, as well as allow access to the ports. |
| Registry | This object provides programmatic access to the registry and the registry settings. Using the Registry object, you can determine whether keys exist, determine values, change values, and delete keys. |
| Screen | This provides the capability to work with one or more screens that may be attached to the computer. |

There is a lot to the My.Computer namespace, and it is impossible to cover all or even most of it. For an example that uses this namespace, we’ll take a look at the FileSystem property. The FileSystem property enables you to easily and logically access drives, directories, and files on the computer.

To illustrate the use of this property, first create a Windows Form with a DataGridView with a single column and a Button control. It should appear as shown in Figure 4-17.

![](img/855329d412afe94041d9d66af91073f1_290_0.png)

FIGURE 4-17

This little application will look in the user’s My Music folder and list all of the .wma files found therein. Once listed, the user of the application will be able to select one of the listed files, and after pressing the Play button, the file will be launched and played inside Microsoft’s Windows Media Player.

The first step after getting the controls on the form in place is to make a reference to the Windows Media Player DLL. You can find this on the COM tab, and the location of the DLL is C:\\WINDOWS\\System32\\wmp.dll. This provides you with an object called WMPLib in the References folder of your solution.

You might be wondering why you would make a reference to a COM object in order to play a .wma file from your application, instead of using the My.Computer.Audio namespace that is provided to you. The Audio property only allows for the playing of .wav files, because to play .wma, .mp3, and similar files, users must have the proper codecs on their machine. These codecs are not part of the Windows OS, but are part of Windows Media Player.

Now that the reference to the wmp.dll is in place, let’s put some code in the Form_Load event:

```
vb
Private Sub Form_Load(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles MyBase.Load
    For Each MusicFile As String In
        My.Computer.FileSystem.GetFiles( _
        My.Computer.SpecialDirectories.MyMusic, _
        FileIO.SearchOption.SearchAllSubDirectories, "*.wma")
        Dim MusicFileInfo As System.IO.FileInfo = _
        My.Computer.FileSystem.GetFileInfo(MusicFile.ToString())
        Me.DataGridView1.Rows.Add(MusicFileInfo.Directory.Name & _
        "\\ " & MusicFileInfo.Directory.Name & "\\" & MusicFileInfo.Name)
    Next
End Sub
```

Code snippet from MusicPlayerForm1.vb

In this example, the My.Computer.FileSystem.GetFiles method points to the My Music folder through the use of the SpecialDirectories property. This property enables logical and easy access to folders such as Desktop, My Documents, My Pictures, Programs, and more. Though it is possible to use just this first parameter with the GetFiles method, this example makes further use of the second parameter, the SearchOption enumeration, which enables you to search all subdirectories. The last parameter defines the wildcard that should be used in searching for elements. In this case, the value of the wildcard is “*.wma”, which instructs the GetFiles method to get only the files that are of type .wma. You could just as easily set it to *.mp3 or even just *.* to get anything contained within the folders. After it is retrieved with the GetFiles method, the file is then placed inside the DataGridView control, again using the My.Computer.FileSystem namespace to define the value of the item placed within the row.

After the Form_Load event is in place, the last event to construct is the Button1_Click event:

```
vb
Private Sub Button1_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles Button1.Click
    Dim MediaPlayer As New WMPLib.WindowsMediaPlayer
    MediaPlayer.openPlayer("My.Computer.FileSystem.SpecialDirectories.MyMusic & _
    "\\" & DataGridView1.SelectedCells.Item(0).Value)
End Sub
```

Code snippet from MusicPlayerForm1.vb

From this example, you can see that it is pretty simple to play one of the provided .wma files. It is as simple as creating an instance of the WMPLib.WindowsMediaPlayer object and using the openPlayer method, which takes as a parameter the location of the file to play. In this case, you are again using the SpecialDirectories property. The nice thing about using this property is that whereas it could be more difficult to find the user’s My Music folder due to the username changing the actual location of the files that the application is looking for, using the My namespace enables it to figure out the exact location of the items. When built and run, the application provides a list of available music files, enabling you to easily select one for playing in the Media Player. This is illustrated in Figure 4-18.

Though it would be really cool if it were possible to play these types of files using the Audio property from the My.Computer namespace, it is still possible to use the My.Computer.Audio namespace for playing .wav files and system sounds.
