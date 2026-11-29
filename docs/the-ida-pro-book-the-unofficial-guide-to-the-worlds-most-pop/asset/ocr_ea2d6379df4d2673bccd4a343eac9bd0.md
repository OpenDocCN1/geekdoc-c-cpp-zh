```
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
```

The third argument ❶ to the exception handler function is a pointer to a Windows CONTEXT structure (defined in the Windows API header file winnt.h). The CONTEXT structure is initialized with the contents of all CPU registers as they existed at the time of the exception. An exception handler has the opportunity to inspect and, if desired, modify the contents of the CONTEXT structure. If the exception handler feels that it has corrected the problem that led to the exception, it can notify the operating system that the offending thread should be allowed to continue. At this point the operating system reloads the CPU registers for the thread from the CONTEXT structure that was provided to the exception handler, and execution of the thread resumes as if nothing had ever happened.

In the preceding example, the exception handler begins by accessing the thread's CONTEXT ❷ in order to increment the instruction pointer ❸, thus moving beyond the instruction that generated the exception. Next, the exception's type code (a field within the provided EXCEPTION_RECORD ❹) is retrieved ❺ in order to determine the nature of the exception. This portion of the exception handler deals with the divide-by-zero error ❻, generated in the previous example, by zeroing ❼ all of the x86 hardware debugging registers.⁶ Without examining the remainder of the tElock code, it is not immediately apparent why the debug registers are being cleared. In this case, tElock is clearing values from a previous operation in which it used the debug registers to set four breakpoints in addition to the int 3 seen previously. In addition to obfuscating the true flow of the program, clearing or modifying the x86 debug registers can wreak havoc with software debuggers such as OllyDbg or IDA's own internal debugger. Such anti-debugging techniques are discussed in “Anti-Dynamic Analysis Techniques” on page 449.

# ## Opcode Obfuscation

While the techniques described to this point may provide—in fact, are intended to provide—a hindrance to understanding a program's control

6. In the x86, debug registers 0 through 7 (Dr0 through Dr7) are used to control the use of hardware-assisted breakpoints. Dr0 through Dr3 are used to specify breakpoint addresses, while Dr6 and Dr7 are used to enable and disable specific hardware breakpoints.