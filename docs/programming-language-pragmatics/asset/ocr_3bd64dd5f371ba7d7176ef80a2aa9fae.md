# EXAMPLE 9.45
setjmp and longjmp in C

Intermediate between the anarchy of nonlocal gotos and the generality of call/cc, C provides a pair of library routines entitled setjmp and longjmp. Setjmp takes as argument a buffer into which to capture a representation of the program's current state. This buffer can later be passed as the first argument to longjmp, to restore the captured state. Calls to setjmp return an argument: zero indicates “normal” return; nonzero values (provided as the second argument to longjmp) indicate exceptional “returns” from longjmp. Typical uses look like

```
if (!setjmp(buffer)) {
    /* protected code */
} else {
    /* handler */
}
```

```
switch (setjmp(buffer)) {
    case 0:
    /* protected code */
    break;
    case 1:
    /* handler 1 */
    break;
    ...
    case n:
    /* handler n */
    break;
}
```

When initially called, setjmp returns a 0, and control enters the protected code. If longjmp(buffer, v) is called anywhere within the protected code, or in anything called by that code, then setjmp will appear to return again, this time with a return value of v, causing control to enter a handler. Unlike the closure created by call/cc, the information captured by setjmp has limited extent: the behavior of longjmp(buffer, v) is undefined if the function containing the call to setjmp has returned.

The typical implementation of setjmp and longjmp saves the current machine registers in the setjmp buffer, and restores them in longjmp. There is no list of handlers; rather than “unwinding” the stack, the implementation simply tosses all the nested frames by restoring old values of the sp and fp. The problem with this approach is that the register contents at the beginning of the handler do not reflect the effects of the successfully completed portion of the protected code: they were saved before that code began to run. Any changes to variables that have

# DESIGN & IMPLEMENTATION

# 9.5 setjmp

Because it saves multiple registers to memory, the usual implementation of setjmp is quite expensive—more so than entry to a protected block in the “obvious” implementation of exceptions described above. While implementations are free to use a more efficient, table-driven approach if desired, the usual implementation minimizes the complexity of the run-time system and eliminates the need for linker-supported integration of tables from separately compiled modules and libraries.