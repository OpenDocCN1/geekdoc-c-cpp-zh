```
thread.Join()
End If
thread = Nothing
End Sub
' Call up...
MyBase.Finalize()
End Sub
```

Now all that remains is to call Dispose from within the ConnectForm. A good place to do this is in the Closed event handler:

```
Private Sub ConnectForm_FormClosed(ByVal sender As Object, _
ByVal e As System.Windows.Forms.FormClosedEventArgs) _
Handles Me.FormClosed
If Not _listener Is Nothing Then
_listener.Dispose()
_listener = Nothing
End If
End Sub
```

After the code is compiled again, the application can be closed.

# USING INTERNET EXPLORER IN YOUR APPLICATIONS

A common requirement of modern applications is to display HTML files and other files commonly used with Internet applications. Although the .NET Framework has considerable support for common image formats (such as GIF, JPEG, and PNG), working with HTML used to be a touch trickier in versions 1.0 and 1.1 of the .NET Framework. Life was made considerably easier with the inclusion of the WebBrowser control in the .NET Framework 2.0.

You don't want to have to write your own HTML parser, so using this control to display HTML pages is, in most cases, your only option. Microsoft's Internet Explorer was implemented as a standalone component comprising a parser and a renderer, all packaged up in a neat COM object. The WebBrowser control “simply” wraps this COM object. There is nothing to stop you from using this COM object directly in your own applications, but it is considerably easier to use the newer control for hosting Web pages in your applications.

Yes, a COM object. Considering that writing an HTML parser is extremely hard, and writing a renderer is extremely hard, it is easy to conclude that it’s much easier to interop to get Internet Explorer in .NET applications than to have Microsoft try to rewrite a managed version of it just for .NET. Maybe we will see “Internet Explorer .NET” eventually, but for now you have to use interop.

# Windows Forms and HTML — No Problem!

These sections demonstrate how to build a mini-browser application. Sometimes you might want to display HTML pages without giving users UI widgets, such as a toolbar or the capability to enter their own URLs. You might also want to use the control in a nonsensual manner. For example, using the WebBrowser control, you can retrieve Web pages and then print the results without ever needing to display the contents.

# Allowing Simple Web Browsing in Your Windows Application

The first step is to create a new Windows Forms Application project called myBrowser. On the default form, change the name to MainForm place a single TextBox control (named AddressField) and the WebBrowser control (named TheBrowser), as shown in Figure 29-9.