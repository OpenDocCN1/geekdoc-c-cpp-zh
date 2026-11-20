If you hover the mouse cursor over any of the options, a tooltip will be displayed explaining the option.

You have several options for the Project style. I’ll select the MFC Standard option and suggest that you do the same. I also selected Windows Native/Default from the Visual style and colors drop-down list. This makes the application appearance the same as your current operating system.

You can also choose how the MFC library is used in your project. The default choice of using the MFC library as a shared DLL (Dynamic Link Library) means that your program links to MFC routines at run time. This reduces the size of the executable file that you’ll generate, but requires the MFC DLL to be on the machine that’s running it. Your application’s .exe module and the MFC .dll together may be bigger than if you statically link the MFC library. If you opt for static linking, the MFC library routines are included in the executable module for your program when it is built. If you keep the default option, several programs running simultaneously using the dynamic link library can all share a single copy of the library in memory.

If you select Document Template Properties in the left pane of the dialog, you can enter a file extension for files that the program creates in the right pane. The extension .txt is a good choice for this example. You can also enter a Filter Name, which is the name of the filter that will appear in Open and Save As dialogs to filter the file list so only files with your file extension are displayed.

If you select User Interface Features from the list in the left pane, you get a further set of options that can be included in your application:

| OPTION | DESCRIPTION |
|---|---|
| Thick Frame | Enables you to resize the application window by dragging a border. It is selected by default. |
| Minimize box | This is also selected by default and provides a minimize box at the top right of the application window. |
| Maximize box | This option is also selected by default and provides a maximize box at the top right of the application window. |
| Minimized | If you select this option, the application starts with the window minimized so it appears as an icon. |
| Maximized | With this option selected, the application starts with the window maximized. |
| System Menu | This provides the main application window with a control-menu box in the title bar. |
| About box | This provides your application with an About dialog. |
| Initial status bar | This adds a status bar at the bottom of the application window containing indicators for CAPS LOCK, NUM LOCK, and SCROLL LOCK and a message line that displays help strings for menus and toolbar buttons. It also adds menu commands to hide or show the status bar. |
| Split window | This provides a splitter bar for each of the application’s main views. |