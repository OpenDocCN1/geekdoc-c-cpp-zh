initial handling for Windows messages. The WinMain() function does not appear explicitly in the project source code, because it is supplied by the MFC class library and is called automatically when the application starts.

# The InitInstance() Function

You can access the code for the InitInstance() function by double-clicking its entry in the Class View after highlighting the CTextEditorApp class — or, if you’re in a hurry, you can just look at the code immediately following the line defining the theApp object. There’s a lot of code in the version created by the MFC Application Wizard, so I just want to remark on a couple of fragments in this function. The first is:

```
SetRegistryKey(_T("Local AppWizard-Generated Applications"));
LoadStdProfileSettings(4); // Load standard INI file options (including MRU)
```

The string passed to the SetRegistryKey() function is used to define a registry key under which program information is stored. You can change this to whatever you want. If I changed the argument to "Horton," information about our program would be stored under the registry key:

```
HKEY_CURRENT_USER\Software\Horton\TextEditor\
```

All the application settings are stored under this key, including the list of files most recently used by the program. The call to the function LoadStdProfileSettings() loads the application settings that were saved last time around. Of course, the first time you run the program, there aren’t any.

A document template object is created dynamically within InitInstance() by the following statement:

```
pDocTemplate = new CSingleDocTemplate(
    IDR_MAINFRAME,
    RUNTIME_CLASS(CTextEditorDoc),
    RUNTIME_CLASS(CMainFrame), // main SDI frame window
    RUNTIME_CLASS(CTextEditorView));
```

The first parameter to the CSingleDocTemplate constructor is a symbol, IDR_MAINFRAME, which defines the menu and toolbar to be used with the document type. The following three parameters define the document, main frame window, and View class objects that are to be bound together within the document template. Because you have an SDI application here, there is only one of each in the program, managed through one document template object. RUNTIME_CLASS() is a macro that enables the type of a class object to be determined at run time.

There’s a lot of other stuff here for setting up the application instance that you need not worry about. You can add any initialization of your own that you need for the application to the InitInstance() function.