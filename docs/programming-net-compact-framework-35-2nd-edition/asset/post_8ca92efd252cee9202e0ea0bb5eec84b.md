
notes. What are the power costs of these operations? It turns out that these are quite expensive, relative to other things you do with this device. The reason is that specialized hardware needs to be turned on and used. Table 2.6 shows the power consumption of the voice recorder and camera applications. Obviously, it costs a lot of power to take pictures. While this is an interesting point, it does not cause us a great deal of concern because the placing of a phone in picture-taking mode tends to be something that is done for only short periods of time.

### Table 2.6: Power Consumption of Multimedia Applications/Devices

| Application | Power Consumption | Usage Time |
|---|---|---|
| Voice recorder | 560 mW | 8.9 hours |
| Camera application | 900 mW | 5.6 hours |

## 2.4 Conclusion

To manage the power usage of your application, you must be able to measure the power usage. This chapter discussed two different ways to measure power consumption on a Windows Mobile device. The software-driven approach is inexpensive and easy to do. It has the disadvantage of being somewhat less accurate. The more accurate approach requires dedicated hardware, which gives you the ability to capture a highly granular set of measurements around how power is used. We hope you will take our advice and tune your applications so that everyone gets the benefit of more efficient power usage and extended battery life.

## 3 Platform Invoke

In this chapter, we discuss Platform Invoke, a .NET feature for calling functions in native Win32 DLLs from managed code.

THIS CHAPTER COVERS Platform Invoke—also known as P/Invoke—a .NET feature for calling functions in native dynamic link libraries (DLLs). Most of the time the .NET Compact Framework provides all the support you need to build programs. Sometimes you need something that is not supported by the .NET Compact Framework but is supported by calling a function in a Win32 DLL. For such cases, there is P/Invoke.

To call a function in a native DLL from managed code, you create a P/Invoke wrapper. A P/Invoke wrapper looks just like a managed-code method declaration. One difference is that a P/Invoke wrapper lacks a function body—just the method name, return type, and parameter information are included. In addition, P/Invoke wrappers need a DllImport attribute to identify the required DLL and specific function name.

Programmers who have worked with the desktop .NET Framework might wonder how the .NET Compact Framework's support for P/Invoke compares with the support found on the desktop. A section later in this chapter, Comparing P/Invoke Support, provides insight into the differences (section starts on page 112).

### 3.1 Overview of P/Invoke

P/Invoke connects two different types of code: managed code and unmanaged code. Table 3.1 lists some of the differences between managed code and native (a term we prefer over “unmanaged”) code.

Managed code is portable code because .NET executables can run on any platform that has the appropriate common language runtime, regardless of the CPU that is present. Managed code is also safe code because a broad set of features helps avoid problems that plague native code: Implicit pointers and automatic memory management eliminate memory leaks, and array boundary protection prevents memory overwrites.

### Table 3.1: Differences between Managed and Unmanaged Code

| | Managed Code | Unmanaged Code |
|---|---|---|
| Alias | Portable code | Native code |
| | Safe code | Unsafe code |
| | .NET code | Win32 code |
| | C# code/Visual Basic .NET code | C code/C++ code |
| Supported languages | C#, Visual Basic .NET | C, C++ |
| EXE/DLL file format | Common Intermediate Language (CIL): CPU-independent machine-level language that is converted to native machine instructions at run-time | Native machine language of the target processor; for example, ARM and x86 |
| Memory management | A garbage collector provides automatic cleanup of allocated objects | Application (or driver) code is responsible for cleaning up memory and Win32 objects. Automatic cleanup is provided upon process termination |
| Safety checking | Yes | No |
| Array boundary protection | Yes | No |
| Support for pointers | Implicit pointer support is built in; explicit pointers require the unsafe keyword. The Marshal* class supports the creation of pointers for passing to unmanaged code | Explicit pointers widely used |

- Experienced Windows programmers will see that P/Invoke is like two older Windows technologies: the thunks that date back to Windows 1.x and the proxy/stub elements used in COM to marshal data between operating system processes and across a network in DCOM. Each represents a stateless layer to support a transition—a bridge—between two otherwise disconnected bodies of code. P/Invoke adopts the COM term marshaling to refer to the process of passing data into and receiving return parameters back from unmanaged libraries.

- System.Runtime.InteropServices.Marshal

The term native code comes from the fact that the executable file format uses the native machine instructions of the target processor. It is sometimes called unsafe code because it lacks the protection from memory leaks, bad pointers, and array overruns that the common language runtime provides. We sometimes call it Win32 code because such DLLs are often (but not always) built to directly use the Win32 API.

### 3.1.1 When to Use P/Invoke

Table 3.2 summarizes some of the situations when you are likely to need P/Invoke, as implemented in Version 3.5 of the .NET Compact Framework. We expect access to custom native DLLs to be the most common of these situations. After all, many native DLLs exist, and P/Invoke provides a way to tap into those libraries.

### Table 3.2: Examples of When to Use P/Invoke for Features Not Implemented in Managed Code

| Feature | Comments |
|---|---|
| ActiveSync | ActiveSync is a set of services for connecting a desktop PC with a Windows CE device (see Chapter 9, The Remote API). Most ActiveSync services are provided on the desktop itself so that getting .NET support for ActiveSync involves creating a set of P/Invoke wrappers for the desktop .NET Framework. We provide just such a set with the code that accompanies this book. You can download that code from The Paul Yao Company Web site: www.paul-yao.com/ftbook/code |
| COM components | You can call COM and ActiveX components from your .NET Compact Framework code. This feature is also known as COM Interop |
| Common dialog boxes | Common dialog boxes provide prebuilt dialog boxes for opening and closing files, allowing a user to select a font or a color, and printing. The Compact Framework supports the dialogs for opening and saving files but not the font and color pickers. In such cases, direct calls to the underlying Win32 functions help fill this need |
| Custom controls | Custom controls implemented in native DLLs can be supported in Control Framework Windows Forms applications |
| Custom native DLLs | These can access exported C-callable functions in a DLL. Such DLLs must be specifically built for Windows CE (or Windows Mobile), targeting a specific CPU (DLLs built for the desktop cannot be used in Windows CE or on Windows Mobile devices) |
| Microsoft Message Queue (MSMQ) | MSMQ allows for asynchronous communication between different computers |
| Point-to-point message queues | This interprocess communication feature was introduced in Windows CE Version 4.0. It provides anonymous pipe support for interprocess or interthread communication |
| Real-time threads | Windows CE provides great real-time support, with very consistent response times for the highest-priority thread in the system and for the highest-priority interrupt. When you have hard-real-time requirements, the safest approach to take is to delegate that work to Win32 code. Unexpected delays can occur in managed code due to either of the following: IL JIT (the time taken to convert IL to native machine instructions) or garbage collection (all managed threads are blocked during memory cleanup; native P/Invoke threads run freely without blocking, and block only on return to managed code if garbage collection is running) |
| Running programs | Call the Win32 CreateProcess function to run a program |
| Shell functions | Some very useful Win32 functions have a prefix of SH, which stands for “Shell.” Some of the interesting ones include SHGetSpecialFolderLocation, SHGetSpecialFolderPath, and SHBrowseForFolder (CE .NET 4.0 and later), |
