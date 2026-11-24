
## TABLE 3.2: Examples of When to Use P/Invoke for Features Not Implemented in Managed Code (Continued)

| Feature | Comments |
|---|---|
| Stream interface driver control codes | Windows CE uses stream interface drivers for system services such as a Web server (HTTPD), MSMQ, Universal Plug and Play (UPnP), and the Audio Compression Manager (ACM). This type of driver is also used for device drivers for various types of hardware, including the serial port, the infrared port, and various kinds of disk drives. Full access to these drivers requires the Win32 file I/O functions, including the DeviceIoControl function to send driver-specific control codes |

The other items listed in Table 3.2 are Win32 functions supported by Windows CE but not supported in the .NET Compact Framework itself. The CEFUN tool, also included as a sample with the book's source code, summarizes the available Win32 functions that Windows CE supports. When run on a specific system, this utility provides a list of the functions that are present.

## 3.1.2 Why We Prefer .NET Compact Framework Classes over Win32 Functions

We prefer using the support provided in the .NET Compact Framework over calling Win32 functions. We have several reasons. First is the automatic memory cleanup. By contrast, Win32 functions that create system objects require you to call the associated cleanup function. For example, if you create a bitmap by calling the Win32 CreateDIBSection function, you must later call the DeleteObject function to clean up the bitmap's memory.

Failure to clean up causes memory leaks. On a desktop or server system with gigabytes of RAM, memory leaks cause the system to slow down and eventually crash. On a mobile or embedded system, which typically has much less memory than a desktop or server system, a similar memory leak will cause a crash to occur sooner.

A second reason we prefer .NET functions is portability. An application written today—for either the full .NET Framework or the .NET Compact Framework—is more portable than a comparable Win32 program. This portability is largely the result of managed code being built on higher-level abstractions. Microsoft has made and will continue to make significant investments in porting the managed-code libraries to a broader range of hardware and software platforms. The same cannot be said of the underlying machine instruction sets on which native DLLs are built.

Third, related to portability is the issue of trust and security. Code that uses P/Invoke is less trusted than code that does not—the part of the common language runtime that is responsible for security can look at CIL code and determine whether it is safe to run. When it cannot be verified as being safe, it is called *unsafe code*. The current version of the .NET Compact Framework does nothing to prevent unsafe code from running, but we cannot guarantee that this will not change in the future.

A fourth reason we prefer managed functions is that more work is required to call Win32 functions with P/Invoke. You have to create a function declaration, as well as constants and data structures to support that function. By comparison, managed functions are available by adding references to the required assembly and namespace.

### 3.1.1.3 Porting Native Code to Managed Code

We like managed code, but our enthusiasm has a limit. Programmers in our training classes often ask when it makes sense to port native DLLs to run as managed DLLs. Our answer: “It depends.”

If you have built and deployed a native DLL, you have invested time and money. We suggest you consider using that DLL as it is. Microsoft will probably continue to support that family of CPUs and the Win32 instruction set for the sake of compatibility with its own existing software. We make this recommendation because we sometimes hear that developers think they need to eliminate their own native libraries for the sake of future compatibility. Before you port native code to managed code, we recommend that you have a solid business case—some real benefit to your customers—to justify the time and energy it will take.

There are, of course, reasons to port. First, libraries with large amounts of user interface can benefit from being ported because running as a managed-code library can simplify interoperating with .NET Compact Framework–based user interface features. (You may, however, also lose some features because the .NET Compact Framework controls generally support fewer features than their Win32 counterparts.)

A second reason to port native code to managed code is that debugging P/Invoke code can be difficult. Visual Studio does not support debugging between managed and native code when dealing with .NET Compact Framework code (a feature that is supported for desktop code with the desktop .NET Framework). When a P/Invoke function call fails under the .NET Compact Framework, you get an error message in the form of a .NET exception with few details to help you identify the cause of the failure. To debug a native DLL, you must use Visual Studio's native debugger.

### P/Invoke Debugging Tip

If you are creating P/Invoke wrappers for a large number of DLL functions, it might be worth porting your library (or a portion of your library) to the desktop. When you have your P/Invoke code working on the desktop, you can then port the debugged code back to Windows CE and the .NET Compact Framework.

We suggest this approach because the Visual Studio debugger does not support stepping from managed code into native code for the .NET Compact Framework. This feature is supported on the desktop, however. If you need help with this particularly difficult P/Invoke declaration, build a tiny Win32 DLL for the desktop with that one function. Once you figure out the program in your P/Invoke declaration, you can apply the changes to your device-side code.

A third reason to port a native DLL to a managed DLL is to simplify the packaging and setup of your program, particularly when the software you deploy must run on systems with different CPUs with different instruction sets. As of this writing, all Windows Mobile platforms run on the ARM instruction set. This recommendation applies, then, only if you are building code for a non-Windows Mobile platform and you need to support different target CPUs.

## 3.1.4 Component Object Model (COM) Support

COM support has been an important part of Microsoft's operating system support for many years. COM provides an object-oriented programming (OOP) model for native DLLs. With the rise of .NET, there has been much less emphasis on COM. And yet the need is there because many native COM libraries exist. For example, the Windows Mobile include files have more than 2,400 COM interface definitions.

Managed code can interoperate with COM, through a feature known as COM Interop. The support goes two ways and includes calls from managed code into COM objects. This feature is supported by creating objects known as runtime callable wrappers (RCWs).

COM objects—which are implemented in native libraries—can also call into managed code. This is done through the creation of objects known as COM callable wrappers (CCWs).

## 3.2 Creating P/Invoke Declarations

A P/Invoke declaration—often referred to as a P/Invoke wrapper—follows the same rules for regular function declarations: It must be made within a class, have a return type, and have zero or more parameters. In addition, a P/Invoke wrapper needs these elements:

- The DllImport attribute
- The static keyword
- The extern keyword

To understand how these elements are used together to provide access to native DLL functions, it helps to look at some examples. Let's start with a simple P/Invoke declaration.

### 3.2.1 A Simple Function: MessageBox

A common example used for P/Invoke declarations is the MessageBox function. That is where we are going to start. The MessageBox function is declared in a Win32 include file, winuser.h, as follows:

```
// C++ Win32 declaration
int WINAPI MessageBoxW(HWND hWnd, LPCWSTR lpText,
                       LPCWSTR lpCaption, UINT uType);
```

The W at the end of the function name in this code marks MessageBox as a Unicode function. With few exceptions, 2 all Win32 functions in Windows CE are implemented as Unicode functions, meaning that the string parameters must be 16-bit (UTF-16) Unicode strings. You can either include or omit the W in a P/Invoke declaration because if needed the
