
```asm
⑥ .shrink:00410D8C    int     3           ; Trap to Debugger
.shrink:00410D8D    nop
.shrink:00410D8E    mov     eax, eax
.shrink:00410D90    stc
.shrink:00410D91    nop
.shrink:00410D92    lea     eax, ds:1234h[ebx*2]
.shrink:00410D99    clc
.shrink:00410D9A    nop
.shrink:00410D9B    shr     ebx, 5
.shrink:00410D9E    cld
.shrink:00410D9F    nop
.shrink:00410DA0    rol     eax, 7
.shrink:00410DA3    nop
.shrink:00410DA4    nop
⑦ .shrink:00410DA5    xor     ebx, ebx
⑧ .shrink:00410DA7    div     ebx                 ; Divide by zero
.shrink:00410DA9    pop     dword ptr fs:0
```

The sequence begins by using a call ① to the next instruction ②; the call instruction pushes 00410D7F onto the stack as a return address, which is promptly popped off the stack into the EBP register ③. Next ④, the EAX register is set to the sum of EBP and 46h, or 00410D65, and this address is pushed onto the stack ⑤ as the address of an exception handler function. The remainder of the exception handler setup takes place at ⑥ and ⑦, which complete the process of linking the new exception handler into the existing chain of exception handlers referenced by fs:[0].⁵ The next step is to intentionally generate an exception ⑧, in this case an int 3, which is a software trap (interrupt) to the debugger. In x86 programs, the int 3 instruction is used by debuggers to implement a software breakpoint. Normally at this point, an attached debugger would gain control; in fact, if a debugger is attached, it will have the first opportunity to handle the exception, thinking that it is a breakpoint. In this case, the program fully expects to handle the exception, so any attached debugger must be instructed to pass the exception along to the program. Failing to allow the program to handle the exception may result in an incorrect operation and possibly a crash of the program. Without understanding how the int 3 exception is handled, it is impossible to know what may happen next in this program. If we assume that exception execution simply resumes following the int 3, then it appears that a divide-by-zero exception will eventually be triggered by instructions ⑦ and ⑧.

The exception handler associated with the preceding code begins at address 00410D65. The first portion of this function is shown here:

```asm
.shrink:00410D65 sub_410D65    proc near       ; DATA XREF: .stack:0012FF9C↑o
.shrink:00410D65
.shrink:00410D65 pEXCEPTION_RECORD = dword ptr 4
.shrink:00410D65 arg_4           = dword ptr 8
⑨ .shrink:00410D65 pCONTEXT        = dword ptr 0Ch
```

5. Windows configures the FS register to point to the base address of the current thread's environment block (TEB). The first item (offset zero) in a TEB is the head of a linked list of pointers to exception handler functions, which are called in turn when an exception is raised in a process.

```asm
.shrink:0041D0C5
❶ .shrink:0041D0C5    mov     eax, [esp+pEXCEPTION_RECORD]
❷ .shrink:0041D0C9    mov     ecx, [esp+pCONTEXT]        ; Address of SEH CONTEXT
❸ .shrink:0041D0CD    inc     [ecx+CONTEXT._Eip]         ; Modify saved eip
❹ .shrink:0041D0D3    mov     eax, [eax]                 ; Obtain exception type
❺ .shrink:0041D0D5    cmp     eax, EXCEPTION_INT_DIVIDE_BY_ZERO
.shrink:0041D0DA      jnz     short loc_41D100
❻ .shrink:0041D0DC    inc     [ecx+CONTEXT._Eip]         ; Modify eip again
.shrink:0041D0E2      xor     eax, eax                   ; Zero x86 debug registers
.shrink:0041D0E4      and     [ecx+CONTEXT.Dr0], eax
.shrink:0041D0E7      and     [ecx+CONTEXT.Dr1], eax
.shrink:0041D0EA      and     [ecx+CONTEXT.Dr2], eax
.shrink:0041D0ED      and     [ecx+CONTEXT.Dr3], eax
.shrink:0041D0F0      and     [ecx+CONTEXT.Dr6], 0FFFF0FF0h
.shrink:0041D0F7      and     [ecx+CONTEXT.Dr7], 0DC00h
.shrink:0041D0FE      jmp     short locret_41D160
```

The third argument ❶ to the exception handler function is a pointer to a Windows CONTEXT structure (defined in the Windows API header file winnt.h). The CONTEXT structure is initialized with the contents of all CPU registers as they existed at the time of the exception. An exception handler has the opportunity to inspect and, if desired, modify the contents of the CONTEXT structure. If the exception handler feels that it has corrected the problem that led to the exception, it can notify the operating system that the offending thread should be allowed to continue. At this point the operating system reloads the CPU registers for the thread from the CONTEXT structure that was provided to the exception handler, and execution of the thread resumes as if nothing had ever happened.

In the preceding example, the exception handler begins by accessing the thread's CONTEXT ❷ in order to increment the instruction pointer ❸, thus moving beyond the instruction that generated the exception. Next, the exception's type code (a field within the provided EXCEPTION_RECORD ❹) is retrieved ❺ in order to determine the nature of the exception. This portion of the exception handler deals with the divide-by-zero error ❻, generated in the previous example, by zeroing all of the x86 hardware debugging registers.⁶ Without examining the remainder of the TeLock code, it is not immediately apparent why the debug registers are being cleared. In this case, TeLock is clearing values from a previous operation in which it used the debug registers to set four breakpoints in addition to the int 3 seen previously. In addition to obfuscating the true flow of the program, clearing or modifying the x86 debug registers can wreak havoc with software debuggers such as OllyDbg or IDA's own internal debugger. Such anti-debugging techniques are discussed in “Anti-Dynamic Analysis Techniques” on page 449.

6. In the x86, debug registers 0 through 7 (Dr0 through Dr7) are used to control the use of hardware-assisted breakpoints. Dr0 through Dr3 are used to specify breakpoint addresses, while Dr6 and Dr7 are used to enable and disable specific hardware breakpoints.

## Opcode Obfuscation

While the techniques described to this point may provide—in fact, are intended to provide—a hindrance to understanding a program's control flow, none prevent you from observing the correct disassembled form of a program you are analyzing. Desynchronization had the greatest impact on the disassembly, but it was easily defeated by reformatting the disassembly to reflect the correct instruction flow.

A more effective technique for preventing correct disassembly is to encode or encrypt the actual instructions when the executable file is being created. The obfuscated instructions are useless to the CPU and must be de-obfuscated back to their original form before they are fetched for execution by the CPU. Therefore, at least some portion of the program must remain unencrypted in order to serve as the startup routine, which, in the case of an obfuscated program, is usually responsible for de-obfuscating some or all of the remainder of the program. A very generic overview of the obfuscation process is shown in Figure 21-1.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_466_0.png)

*Figure 21-1: Generic obfuscation process*

As shown, the input to the process is a program that a user wishes to obfuscate for some reason. In many cases, the input program is written using standard programming languages and build tools (editors, compilers, and the like) with little thought required about the obfuscation to come. The resulting executable file is fed into an obfuscation utility, which transforms the binary into a functionally equivalent, yet obfuscated, binary. As depicted, the obfuscation utility is responsible for obfuscating the original program’s code and data sections and adding additional code (a de-obfuscation stub) that performs the task of de-obfuscating the code and data before the original functionality can be accessed at runtime. The obfuscation utility also modifies the program headers to redirect the program entry point to the de-obfuscation stub, ensuring that execution begins with the de-obfuscation process. Following de-obfuscation, execution typically transfers to the entry point of the original program, which begins execution as if it had never been obfuscated at all.

This oversimplified process varies widely based on the obfuscation utility that is used to create the obfuscated binary. An ever-increasing number of utilities are available to handle the obfuscation process. Such utilities offer features ranging from compression to anti-disassembly and anti-debugging techniques. Examples include programs such as UPX⁷ (compressor, also works with ELF), ASPack⁸ (compressor), ASProtect (anti–reverse engineering by the

7. See http://upx.sourceforge.net/.

8. See http://www.aspack.com/.
