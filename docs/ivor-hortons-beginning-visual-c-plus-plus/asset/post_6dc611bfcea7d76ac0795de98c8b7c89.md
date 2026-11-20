
Here, you can see three radio buttons corresponding to the three types of MFC-based DLL that I discussed earlier. You should choose the third option, as shown in the figure.

The two checkboxes below the first group of three radio buttons enable you to include code to support Automation and Windows sockets in the DLL. These are both advanced capabilities within a Windows program, so you don't need either of them here. Automation provides the potential for hosting objects created and managed by one application inside another. Windows sockets provide classes and functionality to enable your program to communicate over a network, but you won't be getting into this as it's beyond the scope of the book. You can click the Finish button and complete creation of the project.

Now that the MFC DLL wizard has done its stuff, you can look into the code that has been generated on your behalf. If you look at the contents of the project in the Solution Explorer pane, you'll see that the MFC DLL wizard has generated several files, including a .txt file that contains a description of the other files. You can read what they're all for in the .txt file, but the two shown in the following table are the ones of immediate interest.

| FILE NAME | CONTENTS |
| :--- | :--- |
| dllmain.cpp | This contains the function DllMain() and is the primary source file for the DLL. |
| ExtDllExample.def | The information in this file is used during compilation. It contains the name of the DLL, and you can also add to it the definitions of those items in the DLL that are to be accessible to a program using the DLL. You'll use an alternative and somewhat easier way of identifying such items in the example. |

When your DLL is loaded, the first thing that happens is that DllMain() is executed, so perhaps you should take a look at that first.

## Understanding DllMain()

If you look at the contents of dllmain.cpp, you will see that the MFC DLL wizard has generated a version of DllMain() for you, as shown here:

```
extern "C" int APIENTRY
DllMain(HINSTANCE hInstance, DWORD dwReason, LPVOID lpReserved)
{
  // Remove this if you use lpReserved
  UNREFERENCED_PARAMETER(lpReserved);

  if (dwReason == DLL_PROCESS_ATTACH)
  {
    TRACE0("EXTDLLExample.DLL Initializing!\n");

    // Extension DLL one-time initialization
    if (!AfxInitExtensionModule(ExtDllExampleDLL, hInstance))
      return 0;
}

// Insert this DLL into the resource chain
// NOTE: If this Extension DLL is being implicitly linked to by
// an MFC Regular DLL (such as an ActiveX Control)
// instead of an MFC application, then you will want to
// remove this line from DllMain and put it in a separate
// function exported from this Extension DLL. The Regular DLL
// that implicitly links to this Extension DLL should explicitly call that
// function to initialize this Extension DLL. Otherwise,
// the CDynLinkLibrary object will not be attached to the
// Regular DLL's resource chain, and serious problems will
// result.

new CDynLinkLibrary(ExtDllExampleDLL);
else if (dwReason == DLL_PROCESS_DETACH)
{
    TRACE0("EXTDLLExample.DLL Terminating!\n");
    // Terminate the library before destructors are called
    AfxTermExtensionModule(ExtDllExampleDLL);
}
return 1;   // ok
}
```

There are three arguments passed to DllMain() when it is called. The first argument, hInstance, is a handle that has been created by Windows to identify the DLL. Every task under Windows has an instance handle that identifies it uniquely. The second argument, dwReason, indicates the reason why DllMain() is being called. You can see this argument being tested in the if statements in DllMain(). The first if tests for the value DLL_PROCESS_ATTACH, which indicates that a program is about to use the DLL, and the second if tests for the value DLL_PROCESS_DETACH, which indicates that a program has finished using the DLL. The third argument is a pointer that's reserved for use by Windows, so you can ignore it.

When the DLL is first used by a program, it's loaded into memory, and the DllMain() function is executed with the argument dwReason set to DLL_PROCESS_ATTACH. This results in the Windows API function AfxInitExtensionModule() being called to initialize the DLL and an object of the class CDynLinkLibrary created on the heap. Windows uses objects of this class to manage extension DLLs. If you need to add initialization of your own, you can add it to the end of this block. Any cleanup you require for your DLL can be added to the block for the second if statement.

## Adding Classes to the Extension DLL

You will use the DLL to contain the implementation of the Sketcher shape classes. Move the files Elements.h and Elements.cpp from the folder containing the source for Sketcher to the folder containing the DLL. Be sure that you move rather than copy the files. Because the DLL is going to supply the shape classes for Sketcher, you don't want to leave them in the source code for Sketcher.

You'll also need to remove Elements.cpp from the Sketcher project once you have copied it to the DLL project. To do this, open the Sketcher project, highlight Elements.cpp in the Solution Explorer pane by clicking the file, and then press Delete. If you don't do this, the compiler complains that it can't find the file when you try to compile the project. Follow the same procedure to get rid of Elements.h from the Header Files folder in the Solution Explorer pane.

![](img/285328c3dc38864544b261ce1963585c_1226_0.png)

FIGURE 20-5

You now need to add Elements.h and Elements.cpp to the extension DLL project, so open the ExtDLLExample project, select the menu option Project > Add Existing Item, and choose the files Elements.cpp and Elements.h from the list box in the dialog box, as shown in Figure 20-5.

You can add multiple files in a single step by holding down the control key while you select from the list of files in the Add Existing Item dialog box. You should eventually see the files you have added in the Solution Explorer pane and all the shape classes displayed in the Class View pane for the project.

The shape classes use the constants VERSION_NUMBER and SELECT_COLOR that you have defined in the file SketcherConstants.h, so copy the definitions for these from the SketcherConstants.h file in the Sketcher project folder to the Elements.cpp file in the folder containing the DLL; you can place them immediately after the #include directives. Note that the VERSION_NUMBER and SELECT_COLOR variables are used exclusively by the shape classes, so you can delete them from the SketcherConstants.h file used in the Sketcher program or just comment them out.

## Exporting Classes from the Extension DLL

The collection of entities in a DLL that can be accessed by a program that is using it is referred to as the interface to the DLL. The process of making an object part of the interface to a DLL is referred to as exporting the object, and the process of accessing an object that is exported from a DLL is described as importing the object.

The names of the classes defined in the DLL that are to be accessible in programs that use it must be identified in some way so that the appropriate links can be established between a program and the DLL. As you saw earlier, one way of doing this is by adding information to the .def file for the DLL. This involves adding what are called decorated names to the DLL and associating each decorated name with a unique identifying numeric value called an ordinal. A decorated name for an object is a name generated by the compiler, which adds an additional string to the name you gave to the object. This additional string provides information about the type of the object or, in the case of a function (for example), information about the types of the parameters to the function. Among other things, it ensures that everything has a unique identifier and enables the linker to distinguish overloaded functions from each other.

Obtaining decorated names and assigning ordinals to export items from a DLL is a lot of work and isn't the best or the easiest approach. A much easier way to identify the classes that you want to
