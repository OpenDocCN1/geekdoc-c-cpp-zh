
## Chapter 14: Working in the Managed Code Environment

### Overview

One of the best reasons to move to Visual Studio .NET is to gain access to the .NET Framework. The .NET Framework enables you to create applications faster and with less code. You can also avoid problems such as "DLL hell." The .NET Framework also provides additional security. For example, the managed control example in Chapter 13 showed you how to sign your controls by assigning them a strong name.

We've already looked at several managed coding examples in the book. For example, you learned how to build a managed console application in Chapter 2. In Chapter 4, you learned how to work with graphics in a managed environment.

This chapter is going to fill in many holes in your managed coding experience. We'll discuss several applications throughout the chapter that demonstrate managed code application and component development. For example, the first section shows how to work with forms in the .NET Framework. The example given is the equivalent of the SDI application in Chapter 2. You'll also learn about one of the benefits of using that managed environment—language interoperability.

The important idea to take away from this chapter is that the .NET Framework makes life a lot easier for the developer, so long as the user can work within the .NET environment. The problem is that this environment is far from ubiquitous. The Visual C++ developer will need to continue working with native EXEs so long as users lack the resources to use the .NET Framework on their machine. Given the current spending habits of IT, you might be working with mixed applications for quite some time.

## Working with Windows Forms

Most of the applications you create will rely on a form of some type. The application might be a dialog-based, single document interface (SDI) or a multiple document interface (MDI) application, but it will still rely on at least one form. Consequently, you'll want to know how forms work in the Visual C++ managed environment and how to create them.

Unfortunately, there's some bad news for Visual C++ developers. This version of Visual C++ .NET won't contain a form designer. Microsoft has promised to add this feature for the next version, but in the meantime you need to create forms by hand using standard code. Fortunately, the process of creating a form isn't too difficult.

You'll also need to overcome some fit and finish problems with the default project. For example, it would be nice to get rid of the console dialog box that appears every time the application starts. The example in this section shows you how.

Begin by creating a Managed C++ application. The example uses a name of CommandLine. After you create the application, open the CommandLine.CPP file. You'll want to change the _tmain() function as shown in Listing 14-1.

### Listing 14-1

```
// This is the entry point for this application
__stdcall WinMain(Int32 hInstance,
Int32 hPrevInstance,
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

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_369_0.png)

Select the Windows (/SUBSYSTEM:WINDOWS) option. This option enables your application to start without the console window.

Windows uses one of several display methods for starting your application. It's interesting to see how this constant changes based on the method you use to start the application. For example, if you start the application within the debugger, Windows will simply tell the application to show itself. Starting from the command line results in a default show request, while the default method from within Windows is to show the window in normal size. The application relies on a set of constants to discover the display mode. You'll want to place these constants outside the class so they'll be generally available. Here are the constants we'll use for this example.

```
// Window show constants.
const SW_HIDE = 0;
const SW_SHOWNORMAL = 1;
const SW_NORMAL = 1;
const SW_SHOWMINIMIZED = 2;
const SW_SHOWMAXIMIZED = 3;
const SW_MAXIMIZE = 3;
const SW_SHOWNOACTIVATE = 4;
const SW_SHOW = 5;
const SW_MINIMIZE = 6;
const SW_SHOWMINNOACTIVE = 7;
const SW_SHOWNA = 8;
const SW_RESTORE = 9;
const SW_SHOWDEFAULT = 10;
const SW_MAX = 10;
```

All of the code used to decipher the command line and display method appears in the constructor for the DirectForm class. Listing 14-2 contains the constructor code.

### Listing 14-2

```
DirectForm::DirectForm(char* lpcmdLine, int nCmdShow)
{
 String *Temp; // Temporary String
 String *Entry[]; // Command Line Entry Array
 Char Separator[] = { ' ' }; // Separator Character
 int Counter; // Loop counter.
 String *DispString; // Display String

 // Create and configure the OK button.
 btnOK = new Button();
 btnOK->Text = "OK";
 btnOK->Location =
 :Point(Width - btnOK->Width - 10, 10);
 btnOK->AddClick(new EventHandler(this, OK_Click));

 // Create and configure the first static text.
 lblStatic1 = new Label();
 lblStatic1->Text = "Window Show Type:";
 lblStatic1->Width = 200;
lblStatic1->Location = ::Point(10, 10);

// Create and configure the Window Type text box.
editWindow = new TextBox();
editWindow->Location = ::Point(10, 30);
editWindow->Width = 200;

// Display text box information based on the
// window show type.
switch (nCmdShow)
{
case SW_SHOWNORMAL:
    editWindow->Text = "SW_SHOWNORMAL or SW_NORMAL";
    break;
case SW_SHOWMINIMIZED:
    editWindow->Text = "SW_SHOWMINIMIZED";
    break;
case SW_SHOWMAXIMIZED:
    editWindow->Text = "SW_SHOWMAXIMIZED or SW_MAXIMIZE";
    break;
case SW_SHOWNOACTIVATE:
    editWindow->Text = "SW_SHOWNOACTIVATE";
    break;
case SW_SHOW:
    editWindow->Text = "SW_SHOW";
    break;
case SW_MINIMIZE:
    editWindow->Text = "SW_MINIMIZE";
    break;
case SW_SHOWMINNOACTIVE:
    editWindow->Text = "SW_SHOWMINNOACTIVE";
    break;
case SW_SHOWNA:
    editWindow->Text = "SW_SHOWNA";
    break;
case SW_RESTORE:
    editWindow->Text = "SW_RESTORE";
    break;
case SW_SHOWDEFAULT:
    editWindow->Text = "SW_SHOWDEFAULT or SW_MAX";
    break;
}

// Create and configure the first static text.
lblStatic2 = new Label();
lblStatic2->Text = "Command Line Parameters:";
lblStatic2->Width = 200;
lblStatic2->Location = ::Point(10, 60);

// Create and configure the Command Line text box.
editCommand = new TextBox();
editCommand->Location = ::Point(10, 80);
editCommand->Multiline = true;
editCommand->Width = 200;
editCommand->Height = 100;
editCommand->ScrollBars = ScrollBars::Both;

// Parse the Command Line.
Temp = lpcmdLine;
Entry = Temp->Split(Separator);
DispString = Entry[0];
for (Counter = 1; Counter < Entry->Length; Counter++)
{
    // Create one display string for each command line entry.
    DispString = DispString->Concat(DispString, "\r\n");
    DispString = DispString->Concat(DispString, Entry[Counter]);
}

// Place the result in the text box.
editCommand->Text = DispString;

// Configure the form.
Text = "Command Line Processing Example";
FormBorderStyle = FormBorderStyle::FixedDialog;
StartPosition = FormStartPosition::CenterScreen;
AcceptButton = btnOK;
Controls->Add(btnOK);
Controls->Add(lblStatic1);
Controls->Add(editWindow);
Controls->Add(lblStatic2);
```
