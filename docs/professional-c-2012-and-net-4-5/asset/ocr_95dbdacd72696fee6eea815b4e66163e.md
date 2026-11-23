For XAML there's the subnamespace Windows .UI.Xaml, which contains several other namespaces, as shown in Figure 31-2. Here you find shapes (Shapes namespace); XAML documents (Documents); data binding (Data); bitmaps, brushes, paths, transformations (Media); touch, mouse, and keyboard input (Input); a XAML reader (Markup); printing of XAML elements (printing); and more.

![](bbox=[0.51, 0.08, 0.89, 0.23])

FIGURE 31-2

Clearly, the namespaces for the Windows Runtime offer a lot of possibilities. Of course, the .NET Framework is huge compared to the Windows Runtime, but the latter is primarily meant for Windows 8 apps; therefore, some parts of the Windows Runtime are not required.

You can use a subset of the .NET Framework together with the Windows Runtime, although some categories of classes are not offered for Windows 8 apps. For example, server-side code is not required for Windows 8 apps. There's no ASP.NET and no hosting part of WCF. The client-side part for WCF is available for Windows 8 apps. Doing communication with a WCF service running on a server is possible with WCF client classes.

Other categories where classes are not available in the subset are removing duplicates, and doing some clean ups. Classes that are available with the Windows Runtime are not duplicated with the .NET Framework for Windows 8 apps. The Windows Runtime already contains an XmlDocument class that deals with the DOM of XML. In the namespace Windows.Data.Xml.Dom, so there's no need for another one in the namespace System.Xml. Clean ups are done with obsolete and unsafe APIs. These are not available anymore, and also classes that directly access the Windows API are missing. That's the role of the Windows Runtime.

# Metadata

Accessing metadata information is possible in the same way with .NET applications as it is with the Windows Runtime. The metadata format is the same. The metadata information defined for .NET is specified by an ECMA standard (ECMA 335), and the same standard has been used with the Windows Runtime.

You can use ildasm to read the metadata of the Windows Runtime libraries with the file extension .winmd. You can find the metadata information for the Windows Runtime in the directory <windows>\system32\WinMetadata. There you will find the files that can be opened using ildasm to read metadata information. However, it's easier to use the Visual Studio Object Browser (see Figure 31-3), which makes use of the metadata information as well.

![](bbox=[0.09, 0.64, 0.75, 0.92])

FIGURE 31-3