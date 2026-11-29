
order to query the debugging status of a given process. If a process is being debugged by a user-space debugger, the return value passed via the supplied pointer will be non-zero. If the process is not being debugged, the return value will be zero. A breakpoint function that always sets the `ProcessDebugPort` return value to zero is shown here:

```c
#define ProcessDebugPort 7
static bpf NtQueryInformationProcess() {
    auto p_ret;
    if (Dword(ESP + 8) == ProcessDebugPort) //test ProcessInformationClass
        p_ret = Dword(ESP + 12);
        if (p_ret) {
            PatchDword(p_ret, 0); //fake no debugger present
        }
        EIP = Dword(ESP); //skip function, just return
        ESP = ESP + 24; //stdcall so clear args from stack
        EAX = 0; //signifies success
    }
    return 0; //don't pause at the breakpoint
}
```

Recall that this function is invoked each time `NtQueryInformationProcess` is called. On entry, the stack pointer is pointing to the saved return address, which lies on top of the five arguments to `NtQueryInformationProcess`. The breakpoint function begins by examining the value of the `ProcessInformationClass` to determine whether the caller is requesting `ProcessDebugInformation`. If the caller is requesting `ProcessDebugPort`, the function continues by retrieving the return value pointer, testing that it is non-null, and finally storing a return value of zero to make it appear that no debugger is attached. In order to skip the remainder of the function, `EIP` is then modified by reading the saved return address, after which `ESP` is adjusted to simulate a `stdcall` return. `NtQueryInformationProcess` returns an `NTSTATUS` code, which is set to 0 (success) before returning.

Another function mentioned in Falliere's article is `NtSetInformationThread`, which is also found in *ntdll.dll*. The prototype for this function is shown here:

```c
NTSTATUS NtSetInformationThread(
    IN HANDLE ThreadHandle,
    IN THREADINFOCLASS ThreadInformationClass,
    IN PVOID ThreadInformation,
    IN ULONG ThreadInformationLength
);
```

The anti-debugging technique involves passing the value `ThreadHideFromDebugger` in the `ThreadInformationClass` parameter, which causes a thread to be detached from a debugger. Bypassing this technique involves the same basic setup as the previous example. The resulting setup code is shown here:

```c
func = LocByName("ntdll_NtSetInformationThread");
AddBpt(func);                  // break at function entry
SetBptCmd(func, "bpt_NtSetInformationThread()");
```

The associated breakpoint function is shown here:

```c
#define ThreadHideFromDebugger 0x11
static bpt NtSetInformationThread() {
    if (Dword(ESP + 8) == ThreadHideFromDebugger) {//test ThreadInformationClass
        EAX = 0;            //STATUS_SUCCESS
        EIP = Dword(ESP);   //just return
        ESP = ESP + 20;     //simulate stdcall
    }
    return 0;
}
```

On entry we test the value of the `ThreadInformationClass` parameter and bypass the function body if the user has specified `ThreadHideFromDebugger`. Bypassing the function body is accomplished by setting our desired return value and modifying the instruction pointer by reading the saved return address off the stack. We simulate the `stdcall` return by making a 20-byte adjustment to `ESP`.

The last function that we will discuss, whose use as an anti-debugging technique is also discussed in Pallière's article, is `OutputDebugStringA` from `kernel32.dll`. The prototype of this function is shown here:

```c
void WINAPI OutputDebugStringA(
    __in_opt  LPCSTR lpOutputString
);
```

In this example, `WINAPI` is a synonym for `_stdcall` and is used to specify the calling convention employed by `OutputDebugStringA`. Strictly speaking, this function has no return value, as specified by the `void` return type in its prototype; however, according to the article, this function “returns” 1 when no debugger is attached to the calling process, and it “returns” the address of the string passed as a parameter if it is called while a debugger is attached to the calling process. Under normal circumstances, `_stdcall` functions that do return a value return that value in the `EAX` register. Since `EAX` must hold some value when `OutputDebugStringA` returns, it can be argued that this is the return value of the function; however, since the official return type is `void`, there is no documentation or guarantee as to what value `EAX` may actually hold in this case. This particular anti-debugging technique relies on the observed behavior of the function. One solution to the observed change in return values is to ensure that `EAX` contains 1 whenever `OutputDebugStringA` returns. The following IDC code implements this technique:

```idc
func = LocByName("kernel32_OutputDebugStringA");
AddBpt(func);
//fix the return value as expected in non-debugged processes
//also adjust EIP and ESP
@ SetBptCnd(func, "1\"(EAX == 1) && (EIP = Dword(ESP)) && (ESP = ESP + 8))");
```

This example uses the same technique for automatically locating the end of the `OutputDebugStringA` function that we used in the preceding examples. However, in contrast to the preceding example, the work that needs to be done when the breakpoint is hit is simple enough to be specified in an IDC expression `@` (rather than requiring a dedicated function). In this case, the breakpoint expression modifies (note this is assignment rather than comparison) the `EAX` register to ensure that it contains 1 when the function returns and also adjusts `EIP` and `ESP` to bypass the function. The breakpoint condition is negated to cause the breakpoint to be skipped in all cases, because the result of the Boolean `and` expression is always expected to be nonzero.

A script (`HideDebugger.idc`) combines all of the elements presented in this section into a useful tool for simultaneously initiating debugging sessions and implementing measures to combat anti-debugging attempts and is available on the book's website. For more information on hiding the presence of the debugger, please see Ilfak's blog, where he presents several hiding techniques.$^{10}$

# IdaStealth

While the `HideDebugger` script discussed in the previous section is useful for demonstrating some basic programmatic interaction with the debugger and some basics of library function hooking, the total number of known anti-debugging techniques and the complexity of these techniques argue for more robust anti-anti-debugging than can be provided by a simple script. Fortunately, the IdaStealth plug-in is designed to meet our needs for a power debugger-hiding capability. Written by Jan Newger, IdaStealth was the winner of Hex-Rays' 2009 plug-in writing contest. The plug-in is written in C++ and is available in both source and binary form.

| Name | IDAStealth |
| :--- | :--- |
| Author | Jan Newger |
| Distribution | C++ Source and binary |
| Price | Free |
| Description | Windows debugger-hiding plug-in |
| Information | http://www.newgre.net/idastealth/ |

The binary components of IDAStealth consist of a plug-in and a helper library, both of which need to be installed to `<IDADIR>/plugins`. Upon initial activation, IDAStealth presents the configuration dialog shown in Figure 25.6.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_586_0.png)

*Figure 25-6: IDAStealth configuration dialog*

Several tabs full of options allow you to decide which anti-anti-debugging techniques you wish to employ. Once activated, IDAStealth implements evasion techniques for virtually every known debugger-detection technique, including those discussed in the Falliere article and those addressed by the *HideDebugger.idc* script developed earlier.

## Dealing with Exceptions

Occasionally, programs expect to handle any exceptions generated during their execution. As we saw in Chapter 21, obfuscated programs often go so far as to intentionally generate exceptions as both an anti-control flow technique and an anti-debugging technique. Unfortunately, exceptions are often
