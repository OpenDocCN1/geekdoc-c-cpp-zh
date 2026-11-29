```
```c
/*
 * This function is required to register my_breakpoint_condition
 * as a breakpoint conditional expression
 */
static main() {
    auto addr;
    addr = ScreenEA();
    AddBpt(addr);
    SetBptCnd(addr, "my_breakpoint_condition()");
}
```
```

The complexity of my_breakpoint_condition is entirely up to you. In this example, each time the breakpoint is hit, a dialog will be displayed asking the user if she would like to continue execution of the process or pause at the current location. The value returned by my_breakpoint_condition is used by the debugger to determine whether the breakpoint should be honored or ignored.

Programmatic control of the debugger is possible from both the SDK and through the use of scripts. Within the SDK, IDA utilizes an event-driven model and provides callback notifications to plug-ins when specific debugger events occur. Unfortunately, IDA's scripting capabilities don't facilitate the use of an event-driven paradigm within scripts. As a result, Hex-Rays introduced a number of scripting functions that allow for synchronous control of the debugger from within scripts. The basic approach required to drive the debugger using a script is to initiate a debugger action and then wait for the corresponding debugger event code. Keep in mind that a call to a synchronous debugger function (which is all you can do in a script) blocks all other IDA operations until the call completes. The following list details several of the debugging extensions available for scripts:

+   - `long GetDebuggerEvent(long wait_evt, long timeout)` — Waits for a debugger event (as specified by `wait_evt`) to take place within the specified number of seconds (-1 waits forever). Returns an event type code that indicates the type of event that was received. Specify `wait_evt` using a combination of one or more `WFNE_xxx` (`WFNE` stands for Wait For Next Event) flags. Possible return values are documented in the IDA help file.
+   - `bool RunTo(long addr)` — Runs the process until the specified location is reached or until a breakpoint is hit.
+   - `bool StepInto()` — Steps the process one instruction, stepping into any function calls.
+   - `bool StepOver()` — Steps the process one instruction, stepping over any function calls. This call may terminate early if a breakpoint is hit.
+   - `bool StepUntilRet()` — Runs until the current function call returns or until a breakpoint is hit.