
| | (a) Generic | (b) UNIX | (c) Win32 |
|---|---|---|---|
| Start of memory | Code | Text | Reserved by OS |
| | Data | Data | Stack |
| | Heap | BSS | Heap |
| | | Heap | Code |
| | | | Constants |
| | | | Static variables |
| End of memory | Stack | Stack | Uninitialized variables |

Figure 2.5. Process memory organization

The code or text segment includes instructions and read-only data. It can be marked read-only so that modifying memory in the code section results in faults. (Memory can be marked read-only by using memory management hardware in the computer hardware platform that supports that feature or by arranging memory so that writable data is not stored in the same page as read-only data.) The data segment contains initialized data, uninitialized data, static variables, and global variables. The heap is used for dynamically allocating process memory. The stack is a last-in, first-out (LIFO) data structure used to support process execution.

The exact organization of process memory depends on the operating system, compiler, linker, and loader—in other words, on the implementation of the programming language. Columns (b) and (c) show possible process memory organization under UNIX and Win32.

## Stack Management

The stack supports program execution by maintaining automatic process-state data. If the main routine of a program, for example, invokes function a(), which in turn invokes function b(), function b() will eventually return control to function a(), which in turn will return control to the main() function (see Figure 2.6).

![](img/306ff08bf9633cc820247ee762b7c9da_48_0.png)

To return control to the proper location, the sequence of return addresses must be stored. A stack is well suited for maintaining this information because it is a dynamic data structure that can support any level of nesting within memory constraints. When a subroutine is called, the address of the next instruction to execute in the calling routine is pushed onto the stack. When the subroutine returns, this return address is popped from the stack, and program execution jumps to the specified location (see Figure 2.7). The information maintained in the stack reflects the execution state of the process at any given instant.

![](img/306ff08bf9633cc820247ee762b7c9da_49_0.png)

## Figure 2.7. Calling a subroutine

In addition to the return address, the stack is used to store the arguments to the subroutine as well as local (or automatic) variables. Information pushed onto the stack as a result of a function call is called a frame. The address of the current frame is stored in the frame or base pointer register. On x86-32, the extended base pointer (ebp) register is used for this purpose. The frame pointer is used as a fixed point of reference within the stack. When a subroutine is called, the calling routine is also pushed onto the stack so that it can be restored when the subroutine exits.

There are two notations for Intel instructions. Microsoft uses the Intel notation

```
mov eax, 4 # Intel Notation
```

GCC uses the AT&T syntax:

```
mov $4, %eax # AT&T Notation
```

Both of these instructions move the immediate value 4 into the eax register. Example 2.4 shows the x86-32 disassembly of a call to foo(MyInt, MyStrPtr) using the Intel notation.

## Example 2.4. Disassembly Using Intel Notation

Click here to view code image

```
01 void foo(int, char *); // function prototype
02
03 int main(void) {
04   int MyInt=1; // stack variable located at ebp-8
05   char *MyStrPtr="MyString"; // stack var at ebp-4
06   /* ... */
07   foo(MyInt, MyStrPtr); // call foo function
08   mov eax, [ebp-4]
09   push eax # Push 2nd argument on stack
10   mov ecx, [ebp-8] # Push 1st argument on stack
11   push ecx # Push the return address on stack and
12   call foo # jump to that address
13   add esp, 8
14   /* ... */
15 }
```

The invocation consists of three steps:

- 1. The second argument is moved into the eax register and pushed onto the stack (lines 8 and 9). Notice how these mov instructions use the ebp register to reference arguments and local variables on the stack.
- 2. The first argument is moved into the ecx register and pushed onto the stack (lines 10 and 11).
- 3. The call instruction pushes a return address (the address of the instruction following the call instruction) onto the stack and transfers control to the foo() function (line 12).

The instruction pointer (eip) points to the next instruction to be executed. When executing sequential instructions, it is automatically incremented by the size of each instruction, so that the CPU will then execute the next instruction in the sequence. Normally, the eip cannot be modified directly; instead, it must be modified indirectly by instructions such as jump, call, and return.

When control is returned to the return address, the stack pointer is incremented by 8 bytes (line 14). (On x86-32, the stack pointer is named esp. The e prefix stands for “extended” and is used to differentiate the 32-bit stack pointer from the 16-bit stack pointer.) The stack pointer pushes to the top of the stack. The direction in which the stack grows depends on the implementation of the pop and push instructions for that architecture (that is, they either increment or decrement the stack pointer). For many popular architectures, including x86, SPARC, and MIPS processors, the stack grows toward lower memory. On these architectures, incrementing the stack pointer is equivalent to popping the stack.

## foo() Function Prologue

A function prologue contains instructions that are executed by a function upon its invocation. The following is the function prologue for the foo() function:

Click here to view code image

```
void foo(int i, char *name) {
    char LocalChar[24];
    int LocalInt;
    push ebp             # Save the frame pointer.
    mov ebp, esp         # Frame pointer for subroutine is set to the
                         # current stack pointer.
    sub esp, 28          # Allocates space for local variables.
    /* ... ... */
}
```

The push instruction pushes the ebp register containing the pointer to the caller’s stack frame onto the stack. The mov instruction sets the frame pointer for the function (the ebp register) to the current stack pointer. Finally, the function allocates 28 bytes of space on the stack for local variables (24 bytes for LocalChar and 4 bytes for LocalInt).

The stack frame for foo() following execution of the function prologue is shown in Table 2.2. On x86, the stack grows toward low memory.

## Table 2.2. Stack Frame for foo() following Execution of the Function Prologue

| Address | Value | Description | Length |
|---|---|---|---|
| 0x0012FF4C | ? | Last local variable—integer: LocalInt | 4 |
| 0x0012FF50 | ? | First local variable—string: LocalChar | 24 |
| 0x0012FF68 | 0x12FF80 | Calling frame of calling function: main() | 4 |
| 0x0012FF6C | 0x401040 | Return address of calling function: main() | 4 |
| 0x0012FF70 | 1 | First argument: MyInt (int) | 4 |
| 0x0012FF74 | 0x40703C | Second argument: pointer to MyString (char *) | 4 |

## foo() Function Epilogue

A function epilogue contains instructions that are executed by a function to return to the caller. The following is the function epilogue to return from the foo() function:

Click here to view code image

```
/* ... ... */
return;
mov esp, ebp           # Restores the stack pointer.
pop ebp                # Restores the frame pointer.
ret                    # Pops the return address off the stack
                       # and transfers control to that location.
}
```

This return sequence is the mirror image of the function prologue shown earlier. The mov instruction restores the caller’s stack pointer (esp) from the frame pointer (ebp). The pop instruction restores the caller’s frame pointer from the stack. The ret instruction pops the return address in the calling function off the stack and transfers control to that location.

## Stack Smashing
