
be used as learning tools, to step through sample code and understand in detail how it functions.

Debugging is normally done at run time to determine why a driver is failing. The exception to this rule is that kernel debuggers can also be used to analyze crash-dump files. If you are new to driver development, you will find kernel debugging a bit different from application debugging. One immediately noticeable difference is that kernel debugging requires three hardware components:

- A host computer running WinDbg. This is typically the computer that is used to develop and build the driver.

- A test computer running an appropriate build of Windows with the driver installed and kernel debugging enabled. Debugging is typically done with a checked build of the driver because checked builds are much easier to debug. Test computers also often run a checked build of Windows.

- A way for the two computers to communicate. Historically, this was handled by connecting serial ports on the host and test computers with a null-modem cable. An alternative is to use USB or IEEE 1394 cables.

The kernel debugging tools are available as a separate package from WHDC that includes the debugging tools, documentation, and some related files. The procedures for setting up systems for kernel debugging are covered in detail in the debugging documentation.

The debugging package includes two kernel debuggers, WinDbg and KD. They have essentially the same capabilities, but WinDbg has a graphical user interface (GUI) that many developers find convenient. The examples we use are from WinDbg. We will cover a walkthrough of a simple debugging session with Featured Toaster that demonstrates the basics of how to use WinDbg with a KMDF driver.

WinDbg is a debugger, not an IDE like Visual Studio. It comes into play only after you have successfully built the driver and installed it on a test machine. There are two basic ways to use WinDbg:

- Kernel debugging—In this mode, WinDbg is connected to an active test machine and can interact with a running driver.

- Crash dump analysis—If the system crashes, you can use WinDbg to analyze the crash dump data to try to determine the cause.

When you launch WinDbg, you must first point it to the driver's source and symbol files. To start a kernel debugging session, on the File menu, click **Kernel Debug**. You won't be able to do much until the system breaks into the debugger. This essentially stops the test computer and turns its operation over to WinDbg. The following are common ways to cause a test system to break into the debugger:

- You instruct WinDbg to force a break. This can be done from the UI, on the **Debug** menu by clicking **Break**, or by clicking the corresponding toolbar button. You can also run the break command.

- You use WinDbg to dynamically insert breakpoints into the running driver. This approach is quite flexible because it allows breakpoints to be inserted, disabled, enabled, or removed during the debugging session.

- You insert DbgBreakPoint statements in the driver's source code. This approach is simpler but less flexible because the driver must be recompiled and reinstalled to change a breakpoint.

- The driver bug checks and crashes the test computer. At this point, you can use WinDbg to examine crash dump data, but the computer must be rebooted before it can run again. You can force a system crash by running the **.crash** command.

## 8.8.6 Kernel Debugging

With the first two cases in the previous discussion, after the driver breaks into the debugger, you can do most of the usual debugging procedure: examine variables, step through lines of code, examine the call stack, and so on. Much of the interaction with WinDbg is through the command-line interface. There are two basic types of commands:

- **Debugger commands** are native to the debugger and are used to obtain basic information. Commands are typically one or two letter strings, often followed by one or more arguments. For example, **k** and related commands display a thread's stack frame and some related information. When you are finished, use the **g** command to break out of the debugger and return the driver and test computer to normal operation. Some simple commands have corresponding menu items or toolbar buttons, but many can be run from the command line.

Debugger extensions extend the basic set of debugger commands. A number of them are included with the debugger package and are launched from the command window in much the same way as debugger commands. The first character of a debugger extension is always an exclamation point (!), to distinguish it from a debugger command. For example, a particularly useful debugger extension is !analyze, which is used to analyze crash dumps. In addition to the debugger extensions that are included with the debugger package, it is also possible to write custom debugger extensions.

The debugging Help file includes a complete reference for debugging commands, standard debugger extensions, and the API that is used to create custom extensions. In the next section, we will discuss some debugger extensions that were created specifically for KMDF drivers.

## 8.8.7 KMDF Driver Features

Debugging a KMDF driver is similar in many ways to debugging any Kernel Mode Driver. However, some debugging features are specific to KMDF.

### 8.8.7.1 Registry Settings

A number of the WDF debugging features must be enabled by setting registry values for the driver’s Parameters\Wdf subkey. The driver key itself is named the driver and located under HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services.

Table 8.1 summarizes the values that can be added to the Wdf subkey. The features are disabled by default. To enable most of these features, create the associated value and set it to a nonzero number. To enable handle tracking, set TrackHandles to a MULTI_SZ string that contains the names of the objects that you want to track. The settings do not take effect until the next time that the driver is loaded. The simplest way to reload a driver is to use Device Manager to disable and then reenable the driver.

Table 8.1 shows some of the settings.

## Table 8.1 Registry Values

| Category | Type | Tests |
| :--- | :--- | :--- |
| VerifierOn | REG_DWORD | Set to a nonzero value to enable the KMDF verifier. |
| VerifyOn | REG_DWORD | Set to a nonzero value to enable the WDFVERIFY macro. If VerifierOn is set, WDFVERIFY is automatically enabled. |
| DbgBreakOnError | REG_DWORD | Set to a nonzero value to instruct the framework to break into the debugger when a driver calls WdfVerifierDbgBreakPoint. |
| VerboseOn | REG_DWORD | Set to a nonzero value to capture verbose information in the KMDF logger. |
| LogPages | REG_DWORD | Set to a value from 1 to 10 to specify the number of memory pages that the framework assigns to its logger. The default value is 1. |
| VerifierAllocateFailCount | REG_DWORD | Set to a nonzero value to test low-memory conditions. When VerifierAllocateFailCount is set to n, the framework fails every attempt to allocate memory for the driver's objects after the nth allocation. This value works only if VerifierOn is also set. |
| TrackHandles | MULTI_SZ | Set to a MULTI_SZ string that contains the names of one or more object types to track handle references to those types. This feature can help find memory leaks that are caused by unreleased references. To track all objects types, set TrackHandles to "*". |
