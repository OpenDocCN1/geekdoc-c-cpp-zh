in technology, there are certain things that VSTO does that VBA wasn't designed to do, and to a certain degree is not capable of doing. However, there are also certain VBA optimizations within the existing tools with which VSTO can't currently compete.

Office 2007 is also known as Office version 12. Because Microsoft is committed to keeping VBA through Office 2010 (aka version 14), instead of doing a blanket conversion you'll be able to interoperate with existing code. Just like the WPF interop library and the Visual Basic 6.0 interop library, VSTO and VBA have an interop library. Microsoft suggests that companies with complex VBA solutions will probably want to update these Document/Workbook-style solutions with VSTO features, but not necessarily attempt to convert working code and features. Thus, your new VSTO code may call existing VBA functions; and similarly your existing VBA code may start calling your VSTO objects.

There are, of course, limitations to this model, and it isn't one that's recommended for new development. When it comes to the capability to call VBA from VSTO, you can call the Run method on the Office object model. This method accepts the name of a VBA method and a list of parameters. There is no IntelliSense, as what you are doing is making a dynamic run-time call. An example of this call is as follows:

```
Dim result As Integer = Me.Application.Run("MyFunctionAdd", 1, 2)
```

That it's — no special steps or hoops, just a standard call. Of course, your document or workbook needs to already include the VBA function MyFunctionAdd, but that should be apparent. Also note that when you combine VBA and VSTO, you have to handle permissions for both, so plan to spend a little more time building your installation package and permissions. In addition, when you create your first custom VSTO Document or Workbook project, you'll get the warning shown in Figure 25-3.

![](bbox=[0.47, 0.35, 0.88, 0.51])

# FIGURE 25-3

At this point, you may not know whether you want to enable VBA interop within Visual Studio and your VSTO projects. If you've worked with VBA in the past or think you might need to do any VBA, consider enabling access to the VBA project system. As noted in the dialog, while turning this off completely is meant to act as a first layer of defense against the spread of macro viruses, your project will still maintain protection against macro security. Keep in mind that this option is available only to Word Document and Excel Workbook templates.

While this chapter isn't going to focus on security, sometimes — such as when you are enabling VBA macro interop — you do require a few specific settings. While it's possible to call VSTO from VBA in Office 2007/2010, it isn't the default. Starting with Office 2007, it's possible to enable macros, and as part of the creation of a VSTO project on a macro-enabled document, by changing a couple of document properties in your VSTO project, you can reference your VSTO methods and properties from VBA code. This property only begins after you have enabled macros within your document.

Your first step in enabling macros in a document is to ensure that the file is saved as a .docm file instead of a .doc file. The same is true for Excel, where the file type needs to be .xlsm as opposed to .xlsx. By default, documents saved with the extension .docx do not allow macros. Open Word 2007/2010 with your .docm file and press Alt+F11 to open the VBA editor for your document. You can add an actual macro or something as simple as a comment inside a default event handler. Alternatively, you can select a document that already contains a macro.

The demo document has a single macro ProVB, which was created to open a user form and insert the text “Hello World” at the start of the document. Once this is complete, you need to save your document. For this example, call the document VBAInterop. Then, select the Word Macro-Enabled Document type, as shown in Figure 25-4.