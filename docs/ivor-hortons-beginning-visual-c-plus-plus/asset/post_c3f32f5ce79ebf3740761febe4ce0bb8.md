
## Running the Program

To execute the program, press Ctrl+F5. Because you chose CEditView as the base class for the CTextEditorView class, the program is a fully functioning, simple text editor. You can enter text in the window, as shown in Figure 14-12.

![](img/285328c3dc38864544b261ce1963585c_936_0.png)

FIGURE 14-12

Note that the application has scroll bars for viewing text outside the visible area within the window, and, of course, you can resize the window by dragging the boundaries. All the items under all menus are fully operational so you can save and retrieve files, you can cut and paste text, and you can print the text in the window — and all that without writing a single line of code! As you move the cursor over the toolbar buttons or the menu options, prompts appear in the status bar describing the functions that are invoked, and if you let the cursor linger on a toolbar button, a tooltip is displayed showing its purpose. (You’ll learn about toolbars in more detail in Chapter 15.)

## How the Program Works

As in the trivial MFC example you looked at in an earlier chapter, the application object is created at global scope in our SDI program. You can see this if you expand the Global Functions and Variables item in the Class View, and then double-click theApp. In the Editor window, you’ll see this statement:

```
CTextEditorApp theApp;
```

This declares the object theApp as an instance of our application class CTextEditorApp. The statement is in the file TextEditor.cpp, which also contains member function declarations for the application class, and the definition of the CAboutDlg class.

After the object theApp has been created, the MFC-supplied WinMain() function is called. This, in turn, calls two member functions of the theApp object. First, it calls InitInstance(), which provides for any initialization of the application that is necessary, and then Run(), which provides initial handling for Windows messages. The WinMain() function does not appear explicitly in the project source code, because it is supplied by the MFC class library and is called automatically when the application starts.

## The InitInstance() Function

You can access the code for the InitInstance() function by double-clicking its entry in the Class View after highlighting the CTextEditorApp class — or, if you're in a hurry, you can just look at the code immediately following the line defining the theApp object. There's a lot of code in the version created by the MFC Application Wizard, so I just want to remark on a couple of fragments in this function. The first is:

```
SetRegistryKey(_T("Local AppWizard-Generated Applications"));
LoadStdProfileSettings(4); // Load standard INI file options (including MRU)
```

The string passed to the SetRegistryKey() function is used to define a registry key under which program information is stored. You can change this to whatever you want. If I changed the argument to "Horton," information about our program would be stored under the registry key:

```
HKEY_CURRENT_USER\Software\Horton\TextEditor\
```

All the application settings are stored under this key, including the list of files most recently used by the program. The call to the function LoadStdProfileSettings() loads the application settings that were saved last time around. Of course, the first time you run the program, there aren't any.

A document template object is created dynamically within InitInstance() by the following statement:

```
pDocTemplate = new CSingleDocTemplate(
IDR_MAINFRAME,
RUNTIME_CLASS(CTextEditorDoc),
RUNTIME_CLASS(CMainFrame), // main SDI frame window
RUNTIME_CLASS(CTextEditorView));
```

The first parameter to the CSingleDocTemplate constructor is a symbol, IDR_MAINFRAME, which defines the menu and toolbar to be used with the document type. The following three parameters define the document, main frame window, and View Class objects that are to be bound together within the document template. Because you have an SDI application here, there is only one of each in the program, managed through one document template object. RUNTIME_CLASS() is a macro that enables the type of a class object to be determined at run time.

There's a lot of other stuff here for setting up the application instance that you need not worry about. You can add any initialization of your own that you need for the application to the InitInstance() function.

## The Run() Function

The CTextEditorApp class inherits the Run() function from the application base class CWinApp. Because the function is declared as virtual, you can replace the base class version of the function Run() with one of your own, but this is not usually necessary so you don't need to worry about it.

Run() acquires all the messages from Windows destined for the application and ensures that each message is passed to the function in the program designated to service it, if one exists. Therefore, this function continues executing as long as the application is running. It terminates when you close the application.

Thus, you can boil the operation of the application down to four steps:

- 1. Creating an application object, theApp.
- 2. Executing WinMain(), which is supplied by MFC.
- 3. WinMain() calling InitInstance(), which creates the document template, the main frame window, the document, and the view.
- 4. WinMain() calling Run(), which executes the main message loop to acquire and dispatch Windows messages.

## Creating an MDI Application

Now let's create an MDI application using the MFC Application Wizard. Give it the project name Sketcher — and plan on keeping it. You will be expanding it into a sketching program during subsequent chapters. You should have no trouble with this procedure, because there are only a few things that you need to do differently from the process that you have just gone through for the SDI application. For the Application type group of options:

- Leave the default option, Multiple documents; but opt out of Tabbed documents.
- Select MFC standard as the project style and Windows Native/Default as the Visual style and colors option.
- Keep the Use Unicode libraries option.

Under the Document Template Properties set of options in the Application Wizard dialog box:

- Specify the file extension as .ske. You'll see that you automatically get a filter for *.ske documents defined.
- Change the Generated Classes set of options at their default settings so that the base class for the CSketcherView class is CView.

You can see in the dialog box with Generated Classes selected that you get an extra class for your application compared with the TextEditor example, as Figure 14-13 shows.

![](img/285328c3dc38864544b261ce1963585c_939_0.png)

FIGURE 14-13

The extra class is CChildFrame, which is derived from the MFC class CMDIChildWndEx. This class provides a frame window for a view of the document that appears inside the application window created by a CMainFrame object. With an SDI application, there is a single document with a single view, so the view is displayed in the client area of the main frame window. In an MDI application, you can have multiple documents open, and each document can have multiple views. To accomplish this, each view of a document in the program has its own child frame window created by an object of the class CChildFrame. As you saw earlier, a view is displayed in what is actually a separate window, but one which exactly fills the client area of a frame window.

## Running the Program

You can build the program in exactly the same way as the previous example. Then, if you execute it, you get the application window shown in Figure 14-14.

In addition to the main application window, you have a separate document window with the caption Sketch1. Sketch1 is the default name for the initial document, and it has the extension .ske if you save it. You can create additional views for the document by selecting the Window -> New Window menu option.

![](img/285328c3dc38864544b261ce1963585c_939_1.png)

FIGURE 14-14
