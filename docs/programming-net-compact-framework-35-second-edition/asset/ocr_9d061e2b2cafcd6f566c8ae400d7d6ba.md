# TABLE 1.2: The Universe of Mobile and Embedded APIs

| Thick Client APIs | Internet APIs | Managed Spin offs | Older / Obsolete |
| :--- | :--- | :--- | :--- |
| The Win32 API (Win32) | Browser-based application in Internet Explorer Mobile | .NET Micro Framework | Microsoft Mobile Foundation Class (MFC) |
| .NET Compact Framework (NETCF) | Rich Internet applications (RIAs) | XNA Framework | eMbedded Visual Basic |
| | Live Mesh(Mesh Operating Environment, or MOE) | | |
| | Cloud computing (Azure operating system) | | |

calls from .NET Compact Framework code into native DLLs (see Chapter 3, Platform Invoke).

For client/server applications running in connected scenarios, four APIs are worth considering: browser-based applications, rich Internet applications (RIAs), Live Mesh, and the Azure cloud services operating system. As of this writing, only the first item—Web browser-based applications—is fully available and deployable on today's Windows Mobile devices. For building RIAs, you have few choices today: Adobe's Flash Lite is the only mainstream product available; in addition, Microsoft has announced Windows Mobile versions of its Silverlight offering, which will bring a second RIA choice to developers. Live Mesh allows for data synchronization between desktop and Windows Mobile devices. And finally, there is the cloud computing platform known as Microsoft Azure, which was in beta as this book goes to press. While Azure is primarily a server-side technology, Windows Mobile systems can use such “cloud computing” services in the form of a Web services client or through the Windows Communication Foundation (WCF) client.

We include the managed spin offs in this list because they show Microsoft's commitment to managed code. The .NET Micro Framework is a single-threaded embedded operating system that runs entirely on managed code. The best-known products associated with this runtime are the SPOT (Smart Personal Objects Technology) watches, which were first available in early 2004. While SPOT watches have been discontinued, the