
The CompositionContainer just needs a ComposablePartCatalog to find parts. DirectoryCatalog derives from ComposablePartCatalog. Other catalogs are AssemblyCatalog, TypeCatalog, and AggregateCatalog. Here’s a brief description of these catalogs:

- DirectoryCatalog — Searches within a directory.

- The AssemblyCatalog — Searches for parts directly within a referenced assembly. Unlike the DirectoryCatalog, whereby assemblies might change in the directory during runtime, the AssemblyCatalog is immutable and parts cannot change.

- The TypeCatalog — Searches for imports within a list of types. IEnumerable<Type> can be passed to the constructor of this catalog.

- The AggregateCatalog — A catalog of catalogs. This catalog can be created from multiple ComposablePartCatalog objects, and it searches in all these catalogs. For example, you can use an AssemblyCatalog to search for imports within an assembly, two DirectoryCatalog objects to search in two different directories, and an AggregateCatalog that combines the three catalogs for import searches.

When running the sample application (see Figure 30-6), the SimpleCalculator add-in is loaded, and you can do some calculations with operations supported by the add-in. From the AddIns menu, you can start add-ins that implement the interface ICalculatorExtension and see the user interface from these add-ins in the tab control. Information about exports and changes in the directory catalog is shown with the status information at the bottom. You can also remove an ICalculatorExtension add-in from the add-in directory (while the application is not running), copy the add-in to the directory while the application is running, and do a refresh of the add-ins to see the new add-ins during runtime.

![](img/9fdff676649c44eb6299d9627f96c2c3_952_0.png)

FIGURE 30-6

## SUMMARY

In this chapter, you learned about the parts, containers, and catalogs of the Managed Extensibility Framework (MEF). You’ve learned how an application can be built up with complete independency of its parts and dynamically load parts that can come from different catalogs such as an assembly or directory catalog.

The MEF implementation uses attributes or conventions to find and connect add-ins. You’ve seen the new convention-based registration that allows exporting parts without the need of attributes. This allows using parts where you can’t change the source code to add attributes, and also gives the option to create a framework based on MEF that doesn’t require the user of your framework to add attributes for importing the parts.

You’ve also learned how parts can be lazy loaded to instantiate them only when they are needed. Parts can offer metadata that can give enough information for the client to decide if the part should be instantiated or not.

The next chapter covers the basics of the Windows Runtime to create Windows 8 applications.

## Windows Runtime

### WHAT'S IN THIS CHAPTER?

- Windows Runtime overview
- Understanding Language projection
- Using Windows Runtime components
- Handling the life cycle of applications
- Storing application settings
- Defining and using capabilities

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter are found at http://www.wrox.com/remtitle.cgi?isbn=1118314425 on the Download Code tab. The code for this chapter is divided into the following major examples:

- Language Projections
- Lifecycle Management
- App Settings
- Capabilities

### OVERVIEW

Starting with Windows 8, Microsoft offers a new runtime for writing Windows applications with the new style: the Windows Runtime (WinRT). It contains classes with properties, methods, and events, and it uses delegates—so it looks like .NET but it’s a native library. This chapter explains the core fundamentals of the Windows Runtime, demonstrating how it differs from .NET and how you can integrate the two to begin writing Windows 8 applications.

The Windows Runtime is easily accessible from C#, C++, and JavaScript. Although .NET has previously enabled other languages to use the framework, it required the languages to adapt. If you are familiar with JavaScript.NET, then you know that this is a JavaScript language for programming with .NET. In this case, JavaScript code can be used to directly access methods and properties from .NET classes.

Conversely, the Windows Runtime adapts to different languages, enabling developers to work within an environment with which they are familiar, whether it is C#, JavaScript, or C++. Using the Windows Runtime from .NET languages like C# and Visual Basic, the Windows Runtime looks like .NET. Using it from C++, it contains methods that conform to the methods of the C++ Standard Library. Using the Windows Runtime from JavaScript, the methods have names and cases shared with JavaScript libraries.

The Windows Runtime primarily is a replacement for the Windows API. The .NET Framework is in large part a wrapper to the Windows API. It provides managed classes that can be used from C# to access operating system features. The Windows Runtime is a native API. It's just as easy to use as the .NET Framework classes. The .NET Framework is independent of the operating system. You can use .NET 4.5 on Windows Vista, Windows 7, and Windows 8. It is bound to a specific version of the operating system.

The first version of the Windows Runtime is available only with Windows 8. The next version is expected to be available with Windows 9, and this future version is not expected to run on Windows 8. This is very similar to the Windows API. You can also expect compatibility with future versions. Applications written with the Windows Runtime for Windows 8 will run on Windows 9 as well. This is not to be expected in the other direction. If applications are written using Windows 9, it can invoke methods that are not available with Windows 8, and thus the application will not run on Windows 8.

### Comparing .NET and Windows Runtime

With C# Windows 8 applications you can use both the Windows Runtime as well as the .NET Framework. However, not all classes and namespaces are available from the .NET Framework, and sometimes only some methods of classes are available. The Windows Runtime is a sandboxed API that wraps new UI classes and parts of the Windows API.

Namespaces unavailable with the .NET subset for Windows 8 apps are replaced by a corresponding WinRT namespace, as shown in the following table:

| .NET NAMESPACE | WINRT NAMESPACE |
| :--- | :--- |
| System.Net.Sockets | Windows.Networking.Sockets |
| System.Net.WebClient | Windows.Networking.BackgroundTransfer and System.Net.HttpClient |
| System.Resources | Windows.ApplicationModel.Resources |
| System.Security | Windows.Storage |
| System.IsolatedStorage | |
| System.Windows | Windows.UI.Xaml |

### Namespaces

The best way to see what's offered by the Windows Runtime is to look at the namespaces. The classes from the Windows Runtime are grouped within namespaces, similarly to the .NET Framework. Whereas the .NET Framework starts with the System namespace, the Windows Runtime starts with the Windows namespace. In addition, whereas a part of the .NET Framework is a public standard and can be implemented for other platforms (see Mono at http://www.go-mono.com), the Windows Runtime is meant for use only with Windows.

Some of the major namespaces are shown in Figure 31-1. An explanation is given in the following table:

| WINDOWS RUNTIME NAMESPACE | DESCRIPTION |
| :--- | :--- |
| Windows.System | The Windows.System namespace and its subnamespaces contain a Launcher class for launching applications, classes with information about a remote desktop, a ThreadPool and ThreadPoolTimer for working with background tasks, and more. |
| Windows.Foundation | The Windows.Foundation namespace contains subnamespaces for collections, diagnostics, and metadata. |
| Windows.ApplicationModel | Windows.ApplicationModel has subnamespaces to manage licensing with the store, to open the search with the Charms bar, to share data with other apps, to work with contacts, and to create background tasks. |
| Windows.Globalization | Windows.Globalization defines calendars, regions, languages, date, and number formats. |
| Windows.Graphics | Windows.Graphics is for images and printing. |
| Windows.Media | Windows.Media enables accessing audio and video, using the camera, and making use of the PlayTo standard to play videos to other devices. |
| Windows.Data | Windows.Data contains classes for XML, HTML, and JSON. |
| Windows.Devices | Windows.Devices enables interacting with devices and sensors, e.g., using Accelerometer, Compass, Gyrometer, Inclinometer, LightSensor, OrientationSensor, sending SMS, and using geolocation (of course, only if the device supports these options). |
| Windows.Storage | For reading and writing files, the Windows.Storage namespace contains classes such as StorageFile and StorageFolder, but also streams and file pickers, and classes for compression and decompression with the algorithms Mszip, Lzms, Xpress, and XpressHuff. |
| Windows.Security | This namespace contains subnamespaces for security with authentication, credentials, and cryptography. |
| Windows.Networking | Windows.Networking is for client socket programming. There's also a way to start a background transfer that continues when the application goes out of scope for the user. |

![](img/9fdff676649c44eb6299d9627f96c2c3_956_0.png)
