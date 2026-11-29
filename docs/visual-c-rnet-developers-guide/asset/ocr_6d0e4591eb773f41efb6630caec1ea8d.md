# Chapter 12: Working with the .NET Architecture

The .NET Architecture is the central piece of the new .NET programming environment for developers. It includes the .NET Framework, programming languages, and other pieces of the Visual Studio .NET package. In addition, the architecture includes operating system additions in the form of the Common Language Runtime (CLR), Global Assembly Cache (GAC), and other features. Future additions will likely include new operating system support when the .NET server makes its appearance, as well as add-ons such as ODBC .NET that won't ship with Visual Studio .NET. In short, the .NET Architecture represents a new way to create and use applications.

We've already looked at several managed coding examples in the book. You should know that managed code looks different from unmanaged code and can save you coding time in many situations. However, we haven't really discussed the differences up to this point, so you might not understand why .NET represents a better way to code certain types of applications. This chapter helps you understand the .NET architecture better. We'll discuss .NET from a Visual C++ developer perspective, and you'll learn why .NET is actually necessary in certain situations.

# An Overview of .NET

Microsoft's marketing arm is something to behold—it's the reason that Microsoft is in the position that it is right now. However, many developers rightfully complain that it's this marketing staff that produces copious documentation with conflicting information. .NET doesn't have to be a mystery. For most Visual C++ developers, .NET is a combination of three elements:

+   .NET Framework
+   Attributed programming
+   Use of an Intermediate Language (IL)

You've seen other examples of .NET (managed) applications throughout the book, but let's look at another example. Listing 12-1 shows a typical .NET application created with the Managed C++ Application project. You'll find this application in the \Chapter 12\Simple folder of the source code CD.

Note
The example code on the CD includes a few additions you won't find in the listing. For example, you still need to include a Version resource if you want to present a Version tab when someone opens the Properties dialog for your application. Likewise, you need to define assembly information so someone who looks at your code with a disassembler can find the required copyright and contact information. Resources are just as much a requirement for managed applications as they are for unmanaged applications—the wizards don't simply add them automatically.

# Listing 12-1

```
#include "stdafx.h"

// Import the required DLLs.
#using <mscorlib.dll>
#using <system.dll>
#using <System.Windows.Forms.DLL>
```