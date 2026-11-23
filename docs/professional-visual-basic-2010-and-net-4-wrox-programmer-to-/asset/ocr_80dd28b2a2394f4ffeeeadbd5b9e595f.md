required. Because these namespaces contain commonly used classes, it is worthwhile to always include them at the project level.

The following list briefly summarizes some of the namespaces commonly used in Visual Basic 2010 projects:

+   - **System.Collections** — Contains the classes that support various feature-rich object collections. Included automatically, it has classes for arrays, lists, dictionaries, queues, hash tables, and so on.
+   - **System.Collections.Generic** — Ever since .NET 2.0, this namespace has enabled working with the generics capabilities of the framework — a way to build type-safe collections as well as provide generic methods and classes.
+   - **System.Data** — This namespace contains the classes needed to support the core features of ADO.NET.
+   - **System.Diagnostics** — Included in all Visual Basic 2010 projects, this namespace includes the debugging classes. The Trace and Debug classes provide the primary capabilities, but the namespace contains dozens of classes to support debugging.
+   - **System.Drawing** — This namespace contains simple drawing classes to support Windows Application projects.
+   - **System.EnterpriseServices** — Not included automatically, the System.EnterpriseServices implementation must be referenced to make it available. This namespace contains the classes that interface .NET assemblies with COM+.
+   - **System.IO** — This namespace contains important classes that enable you to read and write to files as well as data streams.
+   - **System.Linq** — This namespace contains an object interface to work with disparate data sources in a new and easy manner.
+   - **System.Text** — This commonly used namespace enables you to work with text in a number of different ways, usually in regard to string manipulation. One of the more popular objects that this namespace offers is the StringBuilder object.
+   - **System.Threading** — This namespace contains the objects needed to work with and manipulate threads within your application.
+   - **System.Web** — This is the namespace that deals with one of the more exciting features of the .NET Framework: ASP.NET. This namespace provides the objects that deal with browser-server communications. Two main objects include HttpRequest, which deals with the request from the client to the server, and HttpResponse, which deals with the response from the server to the client.
+   - **System.Web.Services** — This is the main namespace you use when creating Web Services, one of the more powerful capabilities provided with the .NET Framework. This namespace offers the classes that deal with SOAP messages and the manipulation of these messages.
+   - **System.Windows.Forms** — This namespace provides classes to create Windows Forms in Windows Forms Application projects. It contains the form elements.

Of course, to really make use of the classes and other objects in this list, you need more detailed information. In addition to resources such as Visual Studio 2010’s help files, the best source of information is the Object Browser, available directly in the Visual Studio 2010 IDE. You can find it by selecting View ➤ Object Browser if you are using Visual Studio 2010, 2005, or 2003, or View ➤ Other Windows ➤ Object Browser if you are using Visual Studio 2002. The Visual Studio 2010 Object Browser is shown in Figure 4-12.

The Object Browser displays each of the referenced assemblies and enables you to drill down into the various namespaces. Figure 4-12 illustrates how the System.dll implements a number of namespaces, including some that are part of the System namespace. By drilling down into a namespace, you can see some of the classes available. By further selecting a class, the browser shows not only the methods and properties associated with the selected class, but also a brief outline of what that class does.