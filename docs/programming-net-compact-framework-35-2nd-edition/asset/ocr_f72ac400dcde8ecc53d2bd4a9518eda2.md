# TABLE 3.2: Examples of When to Use P/Invoke for Features Not Implemented in Managed Code (Continued)

| Feature | Comments |
|---|---|
| Stream interface driver control codes | Windows CE uses stream interface drivers for system services such as a Web server (HTTPD), MSMQ, Universal Plug and Play (UPnP), and the Audio Compression Manager (ACM). This type of driver is also used for device drivers for various types of hardware, including the serial port, the infrared port, and various kinds of disk drives. Full access to these drivers requires the Win32 file I/O functions, including the DeviceIoControl function to send driver-specific control codes |

The other items listed in Table 3.2 are Win32 functions supported by Windows CE but not supported in the .NET Compact Framework itself. The CEFUN tool, also included as a sample with the book's source code, summarizes the available Win32 functions that Windows CE supports. When run on a specific system, this utility provides a list of the functions that are present.

# 3.1.2 Why We Prefer .NET Compact Framework Classes over Win32 Functions

We prefer using the support provided in the .NET Compact Framework over calling Win32 functions. We have several reasons. First is the automatic memory cleanup. By contrast, Win32 functions that create system objects require you to call the associated cleanup function. For example, if you create a bitmap by calling the Win32 CreateDIBSection function, you must later call the DeleteObject function to clean up the bitmap's memory.

Failure to clean up causes memory leaks. On a desktop or server system with gigabytes of RAM, memory leaks cause the system to slow down and eventually crash. On a mobile or embedded system, which typically has much less memory than a desktop or server system, a similar memory leak will cause a crash to occur sooner.

A second reason we prefer .NET functions is portability. An application written today—for either the full .NET Framework or the .NET Compact Framework—is more portable than a comparable Win32 program. This portability is largely the result of managed code being built on higher-level abstractions. Microsoft has made and will continue to make significant investments in porting the managed-code libraries to a broader range of