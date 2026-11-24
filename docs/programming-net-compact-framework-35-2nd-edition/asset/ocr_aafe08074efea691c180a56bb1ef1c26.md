# 3.1 Overview of P/Invoke

P/Invoke connects two different types of code: managed code and unmanaged code. Table 3.1 lists some of the differences between managed code and native (a term we prefer over “unmanaged”) code.

Managed code is portable code because .NET executables can run on any platform that has the appropriate common language runtime, regardless of the CPU that is present. Managed code is also safe code because a broad set of features helps avoid problems that plague native code: Implicit pointers and automatic memory management eliminate memory leaks, and array boundary protection prevents memory overwrites.

TABLE 3.1: Differences between Managed and Unmanaged Code

| | Managed Code | Unmanaged Code |
|---|---|---|
| Alias | Portable code | Native code |
| | Safe code | Unsafe code |
| | .NET code | Win32 code |
| | C# code/Visual Basic .NET code | C code/C++ code |
| Supported languages | C#, Visual Basic .NET | C, C++ |
| EXE/DLL file format | Common Intermediate Language (CIL): CPU-independent machine-level language that is converted to native machine instructions at run-time | Native machine language of the target processor; for example, ARM and x86 |
| Memory management | A garbage collector provides automatic cleanup of allocated objects | Application (or driver) code is responsible for cleaning up memory and Win32 objects. Automatic cleanup is provided upon process termination |

1. Experienced Windows programmers will see that P/Invoke is like two older Windows technologies: the thunks that date back to Windows 1.x and the proxy/stub elements used in COM to marshal data between operating system processes and across a network in DCOM. Each represents a stateless layer to support a transition—a bridge—between two otherwise disconnected bodies of code. P/Invoke adopts the COM term marshaling to refer to the process of passing data into and receiving return parameters back from unmanaged libraries.