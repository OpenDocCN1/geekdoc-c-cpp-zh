```
char* lpcmdLine,
int nCmdShow)
{
// Create a form instance.
Sample::DirectForm *Dialog;
Dialog = new Sample::DirectForm(lpcmdLine, nCmdShow);
// Run the application by displaying the form.
Application::Run(Dialog);
// Exit.
return 0;
}
```

Listing 14-1 shows the coding for a Windows application. Notice that you receive a handle for the current instance of the application, the previous instance of the application (so you can check for multiple running copies), command line arguments, and the starting display method. As you can see, WinMain() creates an instance of the form, as usual, but passes the command line and display method parameters.

You'll also need to change one of the linker options. Right-click CommandLine in Solution Explorer and choose Properties from the context menu. Select \Linker\System. Click the down arrow in the SubSystem field and you'll see a list of options like the ones shown next.

![](bbox=[0.22, 0.54, 0.65, 0.75])

Select the Windows (/SUBSYSTEM:WINDOWS) option. This option enables your application to start without the console window.

Windows uses one of several display methods for starting your application. It's interesting to see how this constant changes based on the method you use to start the application. For example, if you start the application within the debugger, Windows will simply tell the application to show itself. Starting from the command line results in a default show request, while the default method from within Windows is to show the window in normal size. The application relies on a set of constants to discover the display mode. You'll want to place