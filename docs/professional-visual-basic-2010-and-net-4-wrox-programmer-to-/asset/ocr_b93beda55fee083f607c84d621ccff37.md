```
End Sub
End Class
```

# Code snippet from MainWindow.xaml

Finally, note that the last method is the event handler for the Button2_Click event. As you might expect, this event handles closing the window, an important capability if you hide the outer frame of your window.

At this point you can run the application. If you are using the downloadable package, you should see the results shown in Figure 16-6. If you are creating your own copy of the project, you should see similar results; however, the button in WindowsFormsHost1 should have the incorrect styling.

![](bbox=[0.5, 0.18, 0.88, 0.38])

# FIGURE 16-6

The first item that should jump out at you is that the WinFormInteropCtrl1 has lost the Windows XP visual styling. Referencing back to Figure 16-6, you can confirm that this styling was present in the designer for this control. To resolve this issue, go to the code-behind file for your Window1.xaml file, Window1.xaml.vb. Within the Window1_Loaded method, either before or after the call to create your user control as the child of the control WindowsFormsHost1, add the following line of code:

```
System.Windows.Forms.Application.EnableVisualStyles();
```

Rerun the application. The visual styling is now correct, but you should also be able to see that WPF and Windows Forms render this style differently on a similar control. Thus, you'll want to ensure that you minimize the number of similar controls you reference on different sides of the host boundary. In this case, you simply needed to manually reset the display settings for your control to indicate that it should use the Windows XP styling; however, this styling issue provides an excellent introduction to the next topic.

Note Windows 7 users may experience an added display issue. For some reason Windows 7 and the WPF Interop libraries cause a display issue. The issue goes away when the window is resized, but if you see a ghost image, resize the running window and it will go away. This issue is not shown in Figure 16-6.

One of the options discussed in the preceding chapter that focused on WPF was the capability to change the window style so that the traditional border and controls in the frame were hidden. Once this is done, it is possible to enable transparency and really work on creating a custom look and feel for your application. However, you'll note that the following code is commented out in the online materials. That's because this code is there to illustrate one of the limitations of the WindowsFormsHost control.

```
Private Sub Window_Initialized(ByVal sender As Object, _
    ByVal e As System.Windows.InitializationEventArgs) Handles Me.Initialized
    Me.WindowStyle = System.Windows.WindowStyle.None
    Me.AllowsTransparency = True
End Sub
```

If you enable this code, you'll find that instead of getting your interop control to display, the WPF rendering engine does not render anything. Thus, while the limitations include not being able to use certain types of transparency with the control, this provides a much better illustration of how using a WindowsFormsHost control can affect your application's overall look and feel.

# INTEGRATION LIMITATIONS

The challenge with integration is that these two display models don't operate under the same paradigm. The Windows Forms world and the WindowsFormsHost are based on window handles, also known as Hwnd structures. WPF, conversely, has only a single Hwnd to define its display area for the operating system and