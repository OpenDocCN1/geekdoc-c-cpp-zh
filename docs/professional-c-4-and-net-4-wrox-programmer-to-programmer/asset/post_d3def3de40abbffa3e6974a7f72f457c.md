
## ASSEMBLIES

An assembly is the logical unit that contains compiled code targeted at the .NET Framework. Assemblies are not covered in detail in this chapter because they are covered thoroughly in Chapter 18, “Assemblies,” but we summarize the main points here.

An assembly is completely self-describing and is a logical rather than a physical unit, which means that it can be stored across more than one file (indeed, dynamic assemblies are stored in memory, not on file at all). If an assembly is stored in more than one file, there will be one main file that contains the entry point and describes the other files in the assembly.

Note that the same assembly structure is used for both executable code and library code. The only real difference is that an executable assembly contains a main program entry point, whereas a library assembly does not.

An important characteristic of assemblies is that they contain metadata that describes the types and methods defined in the corresponding code. An assembly, however, also contains assembly metadata that describes the assembly itself. This assembly metadata, contained in an area known as the manifest, allows checks to be made on the version of the assembly, and on its integrity.

> ildasm, a Windows-based utility, can be used to inspect the contents of an assembly, including the manifest and metadata. ildasm is discussed in Chapter 18.

The fact that an assembly contains program metadata means that applications or other assemblies that call up code in a given assembly do not need to refer to the registry, or to any other data source, to find out how to use that assembly. This is a significant break from the old COM way of doing things, in which the GUIDs of the components and interfaces had to be obtained from the registry, and in some cases, the details of the methods and properties exposed would need to be read from a type library.

Having data spread out in up to three different locations meant there was the obvious risk of something getting out of synchronization, which would prevent other software from being able to use the component successfully. With assemblies, there is no risk of this happening, because all the metadata is stored with the program executable instructions. Note that even though assemblies are stored across several files, there are still no problems with data going out of synchronization. This is because the file that contains the assembly entry point also stores details of, and a hash of, the contents of the other files, which means that if one of the files gets replaced, or in any way tampered with, this will almost certainly be detected and the assembly will refuse to load.

Assemblies come in two types: private and shared assemblies.

### Private Assemblies

Private assemblies are the simplest type. They normally ship with software and are intended to be used only with that software. The usual scenario in which you will ship private assemblies is when you are supplying an application in the form of an executable and a number of libraries, where the libraries contain code that should be used only with that application.

The system guarantees that private assemblies will not be used by other software because an application may load only private assemblies that are located in the same folder that the main executable is loaded in, or in a subfolder of it.

Because you would normally expect that commercial software would always be installed in its own directory, there is no risk of one software package overwriting, modifying, or accidentally loading private assemblies intended for another package. And, because private assemblies can be used only by the software package that they are intended for, you have much more control over what software uses them. There is, therefore, less need to take security precautions because there is no risk, for example, of some other commercial software overwriting one of your assemblies with some new version of it (apart from software that is designed specifically to perform malicious damage). There are also no problems with name collisions. If classes in your private assembly happen to have the same name as classes in someone else’s private assembly, that does not matter, because any given application will be able to see only the one set of private assemblies.

Because a private assembly is entirely self-contained, the process of deploying it is simple. You simply place the appropriate file(s) in the appropriate folder in the file system (no registry entries need to be made). This process is known as zero impact (xcopy) installation.

### Shared Assemblies

Shared assemblies are intended to be common libraries that any other application can use. Because any other software can access a shared assembly, more precautions need to be taken against the following risks:

- Name collisions, where another company's shared assembly implements types that have the same names as those in your shared assembly. Because client code can theoretically have access to both assemblies simultaneously, this could be a serious problem.
- The risk of an assembly being overwritten by a different version of the same assembly — the new version is incompatible with some existing client code.

The solution to these problems is placing shared assemblies in a special directory subtree in the file system, known as the _global assembly cache_ (GAC). Unlike with private assemblies, this cannot be done by simply copying the assembly into the appropriate folder — it needs to be specifically installed into the cache. This process can be performed by a number of .NET utilities and requires certain checks on the assembly, as well as the set up of a small folder hierarchy within the assembly cache that is used to ensure assembly integrity.

To prevent name collisions, shared assemblies are given a name based on public key cryptography (private assemblies are simply given the same name as their main file name). This name is known as a _strong name_; it is guaranteed to be unique and must be quoted by applications that reference a shared assembly.

Problems associated with the risk of overwriting an assembly are addressed by specifying version information in the assembly manifest and by allowing side-by-side installations.

## Reflection

Because assemblies store metadata, including details of all the types and members of these types that are defined in the assembly, it is possible to access this metadata programmatically. Full details of this are given in Chapter 14. This technique, known as reflection, raises interesting possibilities, because it means that managed code can actually examine other managed code, and can even examine itself, to determine information about that code. This is most commonly used to obtain the details of attributes, although you can also use reflection, among other purposes, as an indirect way of instantiating classes or calling methods, given the names of those classes or methods as strings. In this way, you could select classes to instantiate methods to call at runtime, rather than at compile time, based on user input (dynamic binding).

## Parallel Programming

The .NET Framework 4 introduces the ability to take advantage of all the dual and quad processors that are out there today. The new parallel computing capabilities provides the means to separate work actions and run these across multiple processors. The new parallel programming APIs that are available now make writing safe multi-threaded code so simple, though it is important to realize that you still need to account for race conditions as well as things such as locks.

The new parallel programming capabilities provide a new Task Parallel Library as well as a PLINQ Execution Engine. Parallel programming is covered in Chapter 20, “Threads, Tasks, and Synchronization.”

## .NET FRAMEWORK CLASSES

Perhaps one of the biggest benefits of writing managed code, at least from a developer’s point of view, is that you get to use the .NET **base class library**. The .NET base classes are a massive collection of managed code classes that allow you to do almost any of the tasks that were previously available through the Windows API. These classes follow the same object model that IL uses, based on single inheritance. This means that you can either instantiate objects of whichever .NET base class is appropriate or derive your own classes from them.

The great thing about the .NET base classes is that they have been designed to be very intuitive and easy to use. For example, to start a thread, you call the `Start()` method of the `Thread` class. To disable a `TextBox`, you set the `Enabled` property of a `TextBox` object to `false`. This approach — though familiar to Visual Basic and Java developers, where respective libraries are just easy to use — will be a welcome relief to C++ developers, who have had to cope with Windows API functions such as `RegisterWndClassEx()`, `IsEqualIID()`, and `CoCreateInstance()`, as well as a whole plethora of functions that require Windows handles to be passed around.

However, C++ developers always had easy access to the entire Windows API, unlike Visual Basic 6 and Java developers who were more restricted in terms of the basic operating system functionality that they have access to from their respective languages. What is new about the .NET base classes is that they combine the ease of use that was typical of the Visual Basic and Java libraries with the relatively comprehensive coverage of the Windows API functions. Many features of Windows are still not available through the base classes, and for those you will need to call into the API functions, but in general, these are now confined to the more exotic features. For everyday use, you will probably find the base classes adequate. Moreover, if you do need to call into an API function, .NET offers a so-called `platform-invoke` that ensures data types are correctly converted, so the task is no harder than calling the function directly from C++ code would have been — regardless of whether you are coding in C#, C++, or Visual Basic 2010.

> WinCV, a Windows-based utility, can be used to browse the classes, structs, interfaces, and enums in the base class library. WinCV is discussed in Chapter 16, “Visual Studio 2010.”

Although Chapter 3 is nominally dedicated to the subject of base classes, after we have completed our coverage of the syntax of the C# language, most of the rest of this book shows you how to use various base classes within the .NET base class library for the .NET Framework 4. That is how comprehensive base classes are. As a rough guide, the areas covered by the .NET 3.5 base classes include the following:

- Core features provided by IL (including the primitive data types in the CTS discussed in Chapter 3)
- Windows GUI support and controls (see Chapters 39, “Windows Forms,” and 35, “Core WPF”)
- Web Forms (ASP.NET is discussed in Chapters 40, “Core ASP.NET,” and 41, “ASP.NET Features”)
- Data access (ADO.NET; see Chapters 30, “Core ADO.NET” 34, “.NET Programming with SQL Server,” and 33, “Manipulating XML”)
- Directory access (see Chapter 32 on the Web, “Directory Services”)
- File system and registry access (see Chapter 29, “Manipulating Files and the Registry”)
- Networking and web browsing (see Chapter 24, “Networking”)
- .NET attributes and reflection (see Chapter 14)
- Access to aspects of the Windows OS (environment variables and so on; see Chapter 21)
- COM interoperability (see Chapter 51 on the Web, “Enterprise Services” and Chapter 26)

Incidentally, according to Microsoft sources, a large proportion of the .NET base classes have actually been written in C#!
