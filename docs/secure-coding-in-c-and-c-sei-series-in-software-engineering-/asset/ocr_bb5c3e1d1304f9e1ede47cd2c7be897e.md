3. System default exception handling. This is a global exception filter and handler for the entire process that is called if no previous exception handler can handle the exception.

Structured and system default exception handling are discussed in the following sections. Vectored exception handling is ignored because it is not widely used in software exploits.

# Structured Exception Handling

SEH is typically implemented at the compiler level through `try...catch` blocks as shown in Example 3.16.

# Example 3.16. A try ... catch Block

Click here to view code image

```
1 try {
2 // Do stuff here
3 }
4 catch (...) {
5 // Handle exception here
6 }
7 finally {
8 // Handle cleanup here
9 }
```

Any exception that is raised during the try block is handled in the matching catch block. If the catch block is unable to handle the exception, it is passed back to the prior scope block. The `__finally` keyword is a Microsoft extension to the C/C++ language and is used to denote a block of code that is called to clean up anything instantiated by the try block. The code is called regardless of how the try block exits.

For structured exception handling, Windows implements special support for per-thread exception handlers. Compiler-generated code writes the address of a pointer to an `EXCEPTION_REGISTRATION` structure to the address referenced by the `fs` segment register. This structure is defined in the assembly language `struc` definition in `EXSUPP.INC` in the Visual C++ runtime source and contains the two data elements shown in Example 3.17.

# Example 3.17. EXCEPTION_REGISTRATION struc Definition

Click here to view code image

```
1 _EXCEPTION_REGISTRATION struc
2 prev dd ?
3 handler dd ?
4 _EXCEPTION_REGISTRATION ends
```

In this structure, `prev` is a pointer to the previous `EXCEPTION_HANDLER` structure in the chain, and `handler` is a pointer to the actual exception handler function.

Windows enforces several rules on the exception handler to ensure the integrity of the exception handler chain and the system:

+   1. The `EXCEPTION_REGISTRATION` structure must be located on the stack.
+   2. The `prev EXCEPTION_REGISTRATION` structure must be at a higher stack address.
+   3. The `EXCEPTION_REGISTRATION` structure must be aligned on a doubleword boundary.
+   4. If the executable image header lists `SAFE_SEH` handler addresses, the handler address must be listed as a `SAFE_SEH` handler. If the executable image header does not list `SAFE_SEH` handler addresses, any structured exception handler may be called.
+   5. Microsoft Visual Studio .NET compilers support building code with SAFE SEH support, but this check is enforced only in Windows XP Service Pack 2.

The compiler initializes the stack frame in the function prologue. A typical function prologue for Visual C++ is shown in Example 3.18. This code establishes the stack frame shown in Table 3.1. The compiler reserves space on the stack for local variables. Because the local variables are immediately followed by the exception handler address, the exception handler address could be overwritten by an arbitrary value resulting from a buffer overflow in a stack variable.

# Example 3.18. Stack Frame Initialization