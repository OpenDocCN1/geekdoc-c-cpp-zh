The auto-start method relies on registry keys that contain command lines to start programs running. When a connection begins, ActiveSync runs all of the programs in one key. When a connection ends, ActiveSync runs all of the programs in the other key. You could put the same program file in each registry key with a different command-line argument to differentiate when you're connecting from when you're disconnecting.

The callback method uses a callback mechanism—a COMInterface—to let you know when the connection state changes. Your program must be running to get this notification. You could rely on the auto-start method to start your program running and then use the callback method to detect specific changes to the connection state.

Let us look at each approach in turn.

# ## 9.3.1 The Auto-Start Approach

When ActiveSync establishes a connection to a Windows CE device, it starts all of the programs listed in its AutoStartOnConnect registry key. When ActiveSync detects that a connection has been dropped, it starts another set of programs, this time the ones listed in the AutoStartOnDisconnect registry key. You can start as many programs as you like, with one registry value entry per program.

An auto-start registry entry is a program command line. Valid command lines include program names, program names with parameters, and data filenames with extensions of registered file types. You can test a command line by typing it into the Run dialog box from the Windows Start menu. Examples of valid auto-start registry entries include the following:

+   - explorer.exe
+   - "explorer" : C:\Temp
+   - "mspaint.exe" MyImage.bmp
+   - MyImage.bmp

As these examples show, you can pass parameters to the program by putting the program name between quotation marks.

Here is the registry key for start connection command lines: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows CE Services\AutoStartOnConnect. The registry key for end connection commands is identical except that the final part is AutoStartOnDisconnect.

The auto-start approach is easy to set up. A disadvantage is that each event starts a program running, which you have to shut down sooner or