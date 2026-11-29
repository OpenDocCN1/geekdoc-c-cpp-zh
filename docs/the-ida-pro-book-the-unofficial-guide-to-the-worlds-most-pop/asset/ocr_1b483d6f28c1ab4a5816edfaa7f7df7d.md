# **Table 21-1: Functions Emulated by x86emu**

| | | | |
|---|---|---|---|
| CheckRemoteDebuggerPresent | GetTickCount | LocalFree | VirtualAlloc |
| CreateThread | GetVersion | NTQuerySystemInformation | VirtualFree |
| GetCurrentThreadId | HeapAlloc | NTQueryInformationProcess | calloc |
| GetCurrentProcess | HeapCreate | NtSetInformationThread | free |
| GetCurrentProcessId | HeapDestroy | RtlAllocateHeap | lstrcat |
| GetModuleHandleA | HeapFree | TlsAlloc | lstrcpy |
| GetProcAddress | IsDebuggerPresent | TlsFree | lstrlen |
| GetProcessHeap | LoadLibraryA | TlsGetValue | malloc |
| GetThreadContext | LocalAlloc | TlsSetValue | realloc |

Emulated behavior for the heap-related functions causes the emulator to manipulate its internal heap implementation (backed by the .heap section) and return a value appropriate to the function being emulated. For example, the value returned by the emulated version of HeapAlloc is an address that is suitable for the emulated program to write data to. When the emulated version of VirtualAlloc is called, a new section is created in the database to represent the newly mapped virtual address space. The emulated version of IsDebuggerPresent always returns false. When emulating LoadLibraryA, the emulator extracts the name of the library being loaded by examining the stack arguments provided to LoadLibraryA. The emulator then attempts to open the named library on the local system so that library's export table can be loaded into the database, and an appropriate library handle^34 value is returned to the caller. When a call to GetProcAddress is intercepted, the emulator examines arguments on the stack to determine which shared library is being referenced; then the emulator parses the library's export table in order to compute the proper memory address of the requested function, which is then returned to the caller. Calls to LoadLibraryA and GetProcAddress are noted in the IDA Output window.

When a function for which x86emu has no internal emulation is called, a dialog similar to the one shown in Figure 21-8 is displayed.

Knowing the name of the function being called, the emulator queries IDA's type library information to obtain the number and types of parameters required by the function. The emulator then digs into the program stack to display all of the arguments that have been passed to the function, along with the type of the argument and the formal parameter name of the argument. Argument types and names are displayed only when type information is available from IDA. The dialog also offers the user a chance to specify a return value, as well as the opportunity to specify the calling convention used by the function (this information may be available from IDA). When the stdcall calling convention is selected, the user should indicate how many arguments (not bytes) should be removed from the stack when the call completes. This information is required in order for the emulator to maintain the integrity of the execution stack across emulated function calls.

34. A Windows library handle uniquely identifies a library within a Windows process. A *library handle* is actually the base address at which the library is loaded into memory.