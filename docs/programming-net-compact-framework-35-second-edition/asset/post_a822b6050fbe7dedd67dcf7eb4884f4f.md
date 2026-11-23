

.NET Framework was excluded from the Compact Framework. For this reason, the Compact Framework does not support any server-side capabilities. Creating the following, then, will require that you rely on the Win32 API.

- Web server: Who would have thought that Windows Mobile (or Windows Embedded CE) might be useful as a Web server? In fact, there are third-party solutions that enable this support. In addition, you could write your own Web server, but it would require quite a bit of code, including all of the network plumbing code.
- Web services client: The Compact Framework helps you create Web services clients, but has no support for building a Web services server. You must instead write your own support using the Win32 API and the native socket library.

In summary, some situations require the Win32 API including for device drivers, when extending the operating system, and to build server-side code. Otherwise, managed code suffices.

### 1.1.1.2 Win32 Weaknesses

Charles Petzold, the Windows programming author, calls Win32 the “assembly language of Windows.” Like CPU-level machine language, Win32 provides a set of low-level primitives. These primitives are not built to be programmer-friendly but rather to make operating system features available to application programs. The Win32 API is notoriously quirky and inconsistent.

One of its quirks involves the lack of inherent support for object-oriented programming (OOP). Most programmers would agree that OOP is a good thing. OOP concepts of encapsulation, inheritance, and polymorphism provide structure and enhance discipline in code. While OOP is pervasive today, it was not when the first version of Windows was being built. Win32—and its Win16 predecessor—were created before OOP tools were widely available to PC programmers. That is the main reason the Win32 API is a procedural programming interface and not an object-oriented programming interface. While it might be argued that Win32 is object-based—with object creation APIs and their associated handles—the API has none of the features normally associated with OOP.

The most significant weakness of the Win32 API is that it requires programmers to be very careful when creating and destroying operating system objects. A failure in this regard creates a memory leak. A memory leak on any system is not good. On a battery-powered device with limited memory (compared to a desktop system), a memory leak can be a very bad thing. Left alone, memory leaks may lead to system crashes and the need to reboot frequently. Tools are available to help detect and eliminate memory leaks, such as those from Entrek Software. 4 Also see Appendix B, Windows API Allocation and Cleanup Functions, for a complete list of all Win32 allocation and the associated cleanup functions.

## 1.1.2 The .NET Compact Framework

Microsoft first created the .NET Framework for desktop and server systems, and then built the .NET Compact Framework as a smaller, client-oriented framework. The two frameworks have a lot in common, including the supported data types as well as a common set of names for namespaces, classes, properties, methods, and events. These common elements were meant to ease the transition for programmers from desktop and server programming to device programming. The common architecture also enables code sharing between desktop and device programming.

In fact, it is quite easy to write Compact Framework code that can run on a desktop or server system. Several factors make this possible, including source-level compatibility and binary compatibility. At the level of the source code, the Compact Framework has an identical naming scheme as the full .NET Framework. Going the other way—taking a full .NET Framework and running on the .NET Compact Framework—is more challenging because the device framework supports a subset of the full framework.

To develop for both desktop and device, create separate Visual Studio projects. The Visual Studio tool set offers minimal support for the simple reason that few developers have expressed the need for this kind of development support. We expect the need to grow, especially as developers build a common code base to run on devices, on desktops, on server systems, and, eventually, on the Microsoft Azure cloud operating system.

At the level of binary compatibility, both frameworks share a common (PE) file format and a common machine-level instruction set (MSIL). This means, for example, that a single managed-code binary file can be deployed to both desktop systems (e.g., Windows Vista) as well as Windows Mobile devices. The operative word here is that it can be deployed, but there are obstacles to this support for binary compatibility.

One obstacle involves calls from managed code to Win32, which are enabled through P/Invoke. While both desktop and device systems have support for Win32, the underlying DLLs have different names. For example, the MessageBox function is deployed in USER32.DLL on the desktop and in COREDLL.DLL in Windows Mobile. This is a small difference, but because the P/Invoke feature requires a hard-coded DLL name, any calls to Win32 functions break binary compatibility.

Another obstacle involves the unsupported set of .NET namespaces and classes. Any reference to an unsupported property, method, or event causes an exception. Therefore, it is helpful to incorporate exception handling when attempting to build binaries that are deployed on different platforms. This will allow you to identify and hopefully fix those situations where an unsupported element is referenced. One way to address this issue involves targeting the .NET Compact Framework first, since its set of supported classes, methods, and properties are smaller than those found on the desktop .NET Framework. Once your code is written, you can then target the full framework to validate that you have, in fact, built an executable file that can support binary portability. Along the way, you want to make sure to avoid calling any of the managed libraries that are specific to the .NET Compact Framework. Portable DLLs and namespaces start with “System” (e.g., System.Windows.Forms), while the nonportable DLLs and namespaces typically start with “Microsoft” (e.g., Microsoft.WindowsMobile.dll).

### 1.1.2.1 Compact Framework Strengths

When should you use the .NET Compact Framework to develop software? You should do so when you are building anything that takes advantage of the strengths of the .NET Compact Framework. Highlights of these strengths include the following.

- Data forms: The Compact Framework has a rich set of user interface controls such as labels, text boxes, menus, and so forth. To support the widest range of target devices, target the Standard devices instead of Professional devices, since Standard devices support a smaller number of controls.

- Portability: As discussed earlier, managed code enables both source-level and binary compatibility. Win32 provides source-level but not binary compatibility of executable files. In other words, binary portability allows a single managed DLL to be deployed and run on both desktop systems and devices. Native DLLs do not allow binary portability, but source-level portability is supported. In other words, with the Win32 API you must build an x86 DLL for desktop systems and a separate, ARM DLL for devices.

- String handling: Managed code does especially well in terms of string handling. Two string classes provide a good start (String and StringBuilder). Regular expressions provide a rich set of string parsing features (see the System.Text.RegularExpressions namespace).
- Data handling: The Compact Framework has rich support for reading and writing relational data through the ADO.NET classes. Support includes access to data stored in a local database (SQL Mobile) as well as remote databases (SQL Server 2005/SQL Server 2008).
- XML: The Compact Framework provides a rich set of services for working with XML, such as parsing and serializing XML-formatted data.
- Web services client: As a client-based runtime library, the Compact Framework provides two different mechanisms to connect to a Web services server: the traditional .NET Web services interface as well as the newer, Windows Communication Foundation (WCF), approach.
- Web browser client: Through its support for the WebBrowser control, the Compact Framework supports the creation of a customized Internet browser experience.

### 1.1.2.2 Compact Framework Weaknesses

For experienced .NET Framework programmers, the biggest issue with the Compact Framework will be getting used to the subset that is supported. While this sounds simple, we use the phrase “stubbing your toe” to refer to the frustration that is typical when any familiar part of any desktop API is not present on a device. At such times, it is best to take a deep breath and remember that its compact size is part of the charm of the Compact Framework. And then, there are always other ways to accomplish most tasks. In part, the frustration comes when you think you have only one line of code left to write and then you suddenly discover that the one line you had in mind involves a method or property that is not present. And one line turns into one week of reinventing the wheel.

Less frustrating, but equally important, is the set of desktop .NET Framework features that are absent from the Compact Framework. One area that is missing is support for server-side code. For example, you cannot use the Compact Framework for an ASP.NET-style Web server. Nor,
