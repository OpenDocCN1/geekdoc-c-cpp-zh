
The first dword contains the value 0FFFFFFFh, indicating that this is the last exception handler record in the chain. The second dword contains the address 7C839AA8 (offset loc_7C839AA8), indicating that the function at loc_7C839AA8 should be called to process any exceptions that may arise during the execution of the process. If we were interested in tracing the handling of any exceptions in this process, we might begin by setting a breakpoint at address 7C839AA8.

Because it is a relatively simple task to walk the SEH chain, a useful feature for the debugger to implement would be a display of the chain of SEH handlers that are installed for the current thread. Given such a display, it should be easy to navigate to each SEH handler, at which point you may decide whether you want to insert a breakpoint within the handler or not. Unfortunately, this is another feature available in OllyDbg that is not available in IDA’s debugger. To address this shortcoming, we have developed an SEH Chain plug-in, which, when invoked from within the debugger, will display the list of exception handlers that are installed for the current thread. An example of this display is shown in Figure 25-12.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_591_0.png)

Figure 25-12: The SEH Chain display

This plug-in utilizes the SDK’s ChooseZ function to display a nonmodal dialog that lists the current exception handler chain. For each installed exception handler, the address of the exception handler record (the two-word list record) and the address of the corresponding exception handler are displayed. Double-clicking an exception handler jumps the active disassembly view (either IDA View-ESP or IDA View-ESP) to the address of the SEH handler function. The entire purpose of this plug-in is to simplify the process of locating exception handlers. The source code for the SEH Chain plug-in may be found on the website for this book.

The flip side of the exception-handling process is the manner in which an exception handler returns control (if it chooses to do so) to the application in which the exception occurred. When an exception handler function is called by the operating system, the function is granted access to all of the CPU register’s contents as they were set at the moment the exception took place. In the process of handling the exception, the function may elect to modify one or more CPU register values prior to returning control to the application. The intent of this process is for an exception handler to be given the opportunity to repair the state of the process sufficiently so that the process may resume normal execution. If the exception handler determines that the process should be allowed to continue, the operating system is notified, and the process’s register values are restored, using any modifications made by the exception handler. As discussed in Chapter 21, some anti-reverse engineering utilities make use of exception handlers to alter a process’s flow of execution by modifying the saved value of the instruction pointer during the exception-handling phase. When the operating system returns control to the affected process, execution resumes at the address specified by the modified instruction pointer.

In his blog post on tracing exceptions, Iffak discusses the fact that Windows SEH exception handlers return control to the affected process via the *ntdll.dll* function *NtContinue* (also known as *ZwContinue*). Since *NtContinue* has access to all of the process's saved register values (via one of its arguments), it is possible to determine exactly where the process will resume execution by examining the value contained in the saved instruction pointer from within *NtContinue*. Once we know where the process is set to resume execution, we can set a breakpoint in order to avoid stepping through operating system code and to stop the process at the earliest opportunity once it resumes execution. The following steps outline the process we need to follow:

- 1. Locate *NtContinue* and set a nonstopping breakpoint on its first instruction.
- 2. Add a breakpoint condition to this breakpoint.
- 3. When the breakpoint is hit, obtain the address of the saved registers by reading the *CONTEXT* pointer from the stack.
- 4. Retrieve the process's saved instruction pointer value from the *CONTEXT* record.
- 5. Set a breakpoint on the retrieved address and allow execution to continue.

Using a process similar to the debugger-hiding script, we can automate all of these tasks and associate them with the initiation of a debugging session. The following code demonstrates launching a process in the debugger and setting a breakpoint on *NtContinue*:

```
static main() {
    auto func;
    RunTo(BeginEA());
    GetDebuggerEvent(WFNE_SUSP, -1);
    func = LocByName("ntdll_NtContinue");
    AddBpt(func);
    SetBptCnd(func, "bpt_NtContinue()");
}
```

The purpose of this code is simply to set a conditional breakpoint on the entry of *NtContinue*. The behavior of the breakpoint is implemented by the IDC function *bpt_NtContinue*, which is shown here:

```
static bpt_NtContinue() {
    auto p_ctx = Dword(ESP + 4);      //get CONTEXT pointer argument
    auto next_eip = Dword(p_ctx + 0x88);    //retrieve eip from CONTEXT
    AddBpt(next_eip);
    SetBptCnd(next_eip, "Warning(\"Exception return hit\" || 1)");
    return 0;       //don't stop
}
```

This function locates the pointer to the process's saved register context information ①, retrieves the saved instruction pointer value from offset 0x88 within the CONTEXT structure ②, and sets a breakpoint on this address ③. In order to make it clear to the user why execution has stopped, a breakpoint condition (which is always true) is added to display a message to the user ④. We choose to do this because the breakpoint was not set explicitly by the user, and the user may not correlate the event to the return from an exception handler.

This example represents a simple means of handling exception returns. Much more sophisticated logic could be added to the breakpoint function bpt_NtContinue. For example, if you suspect that an exception handler is manipulating the contents of debug registers, perhaps to prevent you from setting hardware breakpoints, you might opt to restore the values of the debug registers to known good values prior to returning control to the process being debugged.

### Summary

In addition to their obvious uses in tracking down bugs in software, debuggers may also be used as effective reverse engineering tools. For malware and obfuscated code analysis, the ability to utilize a single application for both static and dynamic analysis can save valuable time and the effort required to generate data with one tool that can be analyzed with a second tool. Given the wide variety of debuggers available today, IDA's debugger may not be the ideal choice for tracking down runtime problems in your applications. However, if you anticipate the need to conduct any reverse engineering of an application or if you simply desire a high-quality disassembly to refer to during the debugging process, IDA's debugger may serve your needs well. In Chapter 26, we conclude the book by covering more advanced features of IDA's debugger, including remote debugging and debugging on Linux and OS X.

## 26 ADDITIONAL DEBUGGER FEATURES

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_594_0.png)

Over the last two chapters, we have covered the majority of the debugger’s basic features including scripting debugger actions, as well as its usefulness in de-obfuscating code. In this chapter, we round out our discussion of the debugger by looking at remote debugging with IDA, the use of the Bochs x86 emulator¹ as a debugging platform, and the Appcall² feature that effectively extends IDA’s scripting capabilities to include any function defined with a process and its associated libraries.

### Remote Debugging with IDA

All versions of IDA ship with server components designed to facilitate remote debugging sessions. In addition, IDA is capable of interfacing with remote gdb sessions that make use of gdb_server or built-in gdb stubs. One of the

- 1. See http://bochs.sourceforge.net/.
- 2. See http://www.hexblog.com/?p=112.
