
Without any Service Pack, Version 2.0 was the last version with support for Windows 98 and Windows Me. Version 2.0 with Service Pack 2 was the last version with official support for Windows 2000.

Following were the main changes in version 2.0:

- Included many API changes
- Included a new hosting API that gave a fine-grain control of multithreading, memory allocation, assembly loading, and more
- Provided full 64-bit support (both x64 and IA64)
- Provided language support for generics
- Improved ASP.NET web controls
- Introduced new data controls with declarative data binding
- Provided new personalization features for ASP.NET (themes, skins, and web parts)
- Introduced the .NET Micro Framework
- Included partial classes
- Included anonymous methods
- Included data tables

## .NET Framework 3.0

On November 21, 2006, .NET Framework 3.0 (codenamed WinFX) was released, and included some managed code APIs that are an integral part of the Windows Vista and Windows Server 2008 operating systems. It is also available for Windows XP SP2 and Windows Server 2003 as a download.

There are no major architectural changes included with this release, but .NET Framework 3.0 consists of four major new components:

- Windows Presentation Foundation (WPF) — A new user interface subsystem and API based on XAML and vector graphics.
- Windows Communication Foundation (WCF) — A service-oriented messaging system that allows programs to interoperate locally or remotely, similar to web services.
- Windows Workflow Foundation (WF) — A service that allows for building task automation and integrated transactions using workflows.
- Windows CardSpace — This securely stores a person's digital identities and provides a unified interface for choosing the identity for a particular transaction (such as logging in to a website).

## .NET Framework 3.5

Version 3.5 of the .NET Framework was released on November 19, 2007, but it is not included with Windows Server 2008. As with .NET Framework 3.0, version 3.5 uses the Common Language Run-time (CLR) version 2.0. In addition, it installs .NET Framework 2.0 SP1 (which installs .NET Framework 2.0 SP2 with 3.5 SP1) and .NET Framework 3.0 SP1 (which installs .NET Framework 3.0 SP2 with 3.5 SP1). These changes do not affect applications written for version 2.0, however.

The .NET Framework 3.5 Service Pack 1 was released on August 11, 2008. This release added new functionality and provided performance improvements, especially with WPF where 20 to 45 percent improvements were expected. Two new data service components were added — the ADO.NET Entity Framework and ADO.NET Data Services.

As with previous versions, a new .NET Compact Framework 3.5 was released with this update. Also, the source code of the Base Class Library in this version has been partially released (for debugging reference only) under the Microsoft Reference Source License.

Following were the changes since version 3.0:

- Included new language features
- Added support for expression trees and lambda methods
- Included extension methods
- Included expression trees to represent high-level source code at run-time
- Included anonymous types
- Included Language Integrated Query (LINQ to Objects, LINQ to XML, LINQ to SQL)
- Included paging support for ADO.NET
- Included an ADO.NET synchronization API to synchronize local caches and server-side data stores
- Included an asynchronous network I/O API
- Included a peer-to-peer networking stack
- Managed wrappers for Windows Management Instrumentation and Active Directory APIs
- Enhanced WCF and WF run-times
- Included support for HTTP pipelining and syndication feeds
- Included ASP.NET Ajax
- Included a new System.CodeDom namespace

## .NET Framework 4.0

Microsoft announced .NET Framework 4.0 on September 29, 2008. The Public Beta was released on May 20, 2009. Following were the most important focuses of this release:

- Parallel extensions to improve support for parallel computing
- Language innovations
- Full support for IronPython, IronRuby, and F#
- Support for a subset of the .NET Framework and ASP.NET with the “Server Core” variant of Windows Server 2008 R2
- Support for code contracts
- Inclusion of the Oslo modeling platform, along with the M programming language

On October 19, 2009, Microsoft released Beta 2 of the .NET Framework 4.0. At the same time, Microsoft announced the expected launch date of .NET Framework 4.0 as March 22, 2010.

In conjunction with .NET Framework 4.0, Microsoft will offer a set of enhancements, codenamed Dublin, for Windows Server 2008 application server capabilities. Dublin will extend IIS to be a “standard host” for applications that use either WCF or WF.

## .NET Compact Framework

In some circumstances, many of us are forced to use resource-constrained computing devices such as smart phones, PDAs, and so on. .NET Compact Framework (CF) a hardware-independent environment for running .NET applications on mobile devices. CF has the same architecture as the full CLR and managed code execution of the .NET Framework, but supports only a subset of the .NET classes, and contains a set of classes created especially for the CF.

## .NET Micro Framework

The .NET Micro Framework is designed for devices with very limited resources. It’s very special because it can run with or without an operating system on the device. It has the following layers directly on the hardware:

- Hardware Abstraction Layer (HAL) that hides the hardware with an abstraction layer.
- Platform Abstraction Layer (PAL) that gives the basic functionality of the missing operating system.
- CLR, Libraries, and User Applications

The typical memory requirement of MF is 200-500 KB (the next smallest .NET implementation, .NET CF, needs around 12 MB), so it’s very effective on remote controllers and other small devices.

Following is a short summary of .NET Micro Framework features:

- It has a very small memory footprint.
- It runs on the “metal” or on an existing operating system.
- It supports embedded peripherals and interconnects.
- It is optimized for low power consumption.
- It has multithreading support.
- Drivers can be written in C#.

## .NET FRAMEWORK ARCHITECTURE

> The Microsoft .NET Center claims, “The .NET Framework is Microsoft’s platform for building applications that have visually stunning user experiences, seamless and secure communication, and the ability to model a range of business processes.”

Following are the components of the .NET Framework:

- Common Language Run-time (CLR) — This provides an abstraction layer over the operating system.
- Base Class Libraries — This is pre-built code for common low-level programming tasks.
- Development frameworks and technologies — These are reusable, customizable solutions for larger programming tasks.

Figure 7-2 shows the execution process of a typical .NET program, represented as the communication paths between the main components.

![](img/82380937858cf194794c233587bd3c1e_331_0.png)

FIGURE 7-2: .NET program execution process

## Common Language Run-time (CLR)

As shown in Figure 7-3, the bottom layer of the .NET Framework is the CLR, which is directly responsible for executing the .NET applications. Following are the main parts of the CLR:

- Common Type System (CTS) — This defines the basic .NET types of the CLR. All of the type definitions, collaborations between them (for example, conversions), and metadata are defined here.
- Common Language Specification — The .NET languages do not support all of the types defined in the CTS by default. The Common Language Specification is the component that defines rules and subsets of types that help developers to use the .NET assemblies in all .NET languages.

![](img/82380937858cf194794c233587bd3c1e_332_0.png)

FIGURE 7-3: Common Language Run-time

The most important part of the CLR is the `mscoree.dll` file that provides the following features:

- Finding the proper assembly
- Loading in the assembly
- Finding the proper type (with the help of the assembly's metadata)
- Translating the Microsoft Intermediate Language (MSIL) code

## Base Class Library

For the reasonable and efficient use of the functions of the CLR and Win32 APIs, developers need a lot of base objects wrapping the functions into well-usable objects by .NET languages. The main goal of the Base Class Library is to provide infrastructure services to the developers — services that provide a good and safe layer above the operating system's Win32 API.

The folder of base classes contains a lot of assemblies. The most important one is the `mscorlib.dll` file, which contains the most-used types and useful functions for general programming. Whatever .NET component you develop, in whatever architecture, you always use the `mscorlib.dll` assembly.
