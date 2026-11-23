# TABLE 9.1: Available RAPI Functions (Continued)

| RAPI Function | Description |
| :--- | :--- |
| CeGetSystemPowerStatusEx | Queries the battery status and whether wall power is available |
| CeGetVersionEx | Queries Windows CE operating system version information |
| CeGlobalMemoryStatus | Queries available memory load, amount of physical memory, and available virtual memory |
| Group 8: Remote Windowing | |
| CeGetClassName | Queries the window class name for a given window handle |
| CeGetWindow | Walks the window hierarchy of the remote device |
| CeGetWindowLong | Queries the state information for an indicated window |
| CeGetWindowText | Queries the text of an indicated window |

If you plan to call ActiveSync from managed code, you need P/Invoke wrappers to access the Win32 ActiveSync libraries. We built two sets of wrappers—one in C# and the other in Visual Basic—that are included with the source code you can download from book’s source code Web site. We used the P/Invoke Wizard introduced in Chapter 3, Platform Invoke, and then fine-tuned the output by hand. As we mentioned earlier, you can download the P/Invoke Wizard from The Paul Yao Company Web site.2

# 9.1.3 RAPI Startup and Shutdown

Like other Win32 API function sets, RAPI has startup and shutdown functions. Before calling any other RAPI function, you must call a startup function: either CeRapiInit or CeRapiInitEx. The difference is that the first function is a blocking function and the second is not.

When startup is a success, your program does its work and then calls the shutdown function, CeRapiUninit. If you call a startup function, you must always call the shutdown function. This is true even if the startup fails. When we have run programs that did not follow this guideline, we’ve noticed that ActiveSync itself stops running properly until the offending program terminates.

2. Details are available at www.paulyao.com/pinvoke.