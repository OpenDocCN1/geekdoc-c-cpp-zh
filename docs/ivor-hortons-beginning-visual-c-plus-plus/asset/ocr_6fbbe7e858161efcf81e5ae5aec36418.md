export from the DLL is to modify the class definitions in Elements.h to include the MFC macro AFX_EXT_CLASS before each class name, as shown in the following for the CLine class:

```
// Class defining a line object
class AFX_EXT_CLASS CLine: public CElement
{
   // Details of the class definition as before...
};
```

The AFX_EXT_CLASS macro indicates that the class is to be exported from the DLL. This has the effect of making the complete class available to any program using the DLL and automatically allows access to any of the data and functions in the public interface of the class.

AFX_EXT_CLASS is defined as __declspec(dllexport) when it appears within an extension DLL and __declspec(dllimport) otherwise. This means that you can use the same macro for exporting entities from a DLL and importing entities into an application. However, the __declspec and __dllimport attributes provide a more general mechanism for exporting and importing entities in a DLL that you can use regardless of whether or not your DLL is an MFC extension, so I will use these in the example, rather than AFX_EXT_CLASS, which is available only with MFC.

Here's how you can use __declspec(dllexport) to export the CLine class from the DLL:

```
// Macro to make the code more readable
#define SKETCHER_API __declspec(dllexport)

// Class defining a line object
class SKETCHER_API CLine: public CElement
{
   // Details of the class definition as before...
};
```

You need to add SKETCHER_API to all the other shape classes, including the base class CElement, in exactly the way as with the CLine class. Why is it necessary to export CElement from the DLL? After all, programs create only objects of the classes derived from CElement, and not objects of the class CElement itself. One reason is that you have declared public members of CElement that form part of the interface to the derived shape classes, and that are almost certainly going to be required by programs using the DLL. If you don't export the CElement class, functions such as GetBoundRect() will not be available. Another reason is that you create variables of type CElement or CElement* in Sketcher, so you need the class definition available for such a definition to compile.

You have done everything necessary to add the shape classes to the DLL. All that remains is for you to compile and link the project to create the DLL.

# Building a DLL

You build the DLL in exactly the same way that you build any other project — by using the Build ➤ Build Solution menu option or selecting the corresponding toolbar button. The output produced is somewhat different, though. You can see the files that are produced in the debug subfolder of the project folder for a Debug build, or in the release subfolder for a Release build. The executable code