
请注意，虽然上一个示例中受 Burneye 保护的二进制文件是 Linux ELF 二进制文件，但 x86emu 在模拟该二进制文件中的指令时没有问题，因为它们都是 x86 指令，无论它们来自哪种操作系统和文件类型。x86emu 同样可以轻松用于 Windows PE 二进制文件，例如本章前面讨论的 UPX 示例。由于当今存在的绝大多数混淆恶意软件都以 Windows 平台为目标，x86emu 包含许多特定于 Windows PE 二进制文件的功能（如前所述）。

使用模拟器解压缩 UPX 二进制文件非常简单。启动模拟器时，应将光标定位在程序入口点（start）。接下来，可以将光标移动到 UPX 导入表重建循环的第一条指令（列表 21-1 中的地址 0040886Ch），然后使用 Run To Cursor 命令允许模拟器运行。此时，二进制文件已被解包，可以使用 Strings 窗口查看所有已解包的库名和函数名，UPX 将使用这些名称构建程序的导入表。如果单步执行列表 21-1 中的代码，最终会遇到以下函数调用：

```
UPX1:00408882    call    dword ptr [esi+808Ch]
```

这类指令在模拟时可能很危险，因为无法立即看出该指令可能指向何处（也就是说，call 指令的目标地址并不明显）。通常，函数调用可能指向两个位置之一：程序代码（.text）段内的函数，或程序正在使用的共享库内的函数。每当遇到 call 指令时，模拟器都会确定目标地址是否位于正在分析的文件的虚拟地址空间内，或者目标地址是否对应于二进制文件已加载的某个库所导出的函数。回想一下，对于 PE 二进制文件，模拟器会加载正在分析的二进制文件所加载的所有库的导出字典。当模拟器确定 call 指令的目标地址超出二进制文件范围时，模拟器会扫描已加载到数据库中的导出表，以确定正在调用哪个库函数。对于 Windows PE 文件，模拟器包含表 21-1 中所列函数的模拟实现。

当模拟器确定调用了这些函数之一时，它会从程序栈中读取任何参数，然后要么执行实际函数在程序真正运行时会执行的相同操作，要么执行某些最小操作并生成一个从模拟程序角度来看似乎正确的返回值。对于 stdcall 函数，模拟器会在完成模拟函数之前正确移除任何栈参数。

## 表 21-1：x86emu 模拟的函数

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

与堆相关的函数的模拟行为会使模拟器操作其内部堆实现（由 .heap 段支持），并返回适合所模拟函数的值。例如，模拟版 HeapAlloc 返回的值是一个地址，模拟程序可以将数据写入该地址。调用模拟版 VirtualAlloc 时，会在数据库中创建一个新节，以表示新映射的虚拟地址空间。模拟版 IsDebuggerPresent 始终返回 false。模拟 LoadLibraryA 时，模拟器通过检查提供给 LoadLibraryA 的栈参数来提取正在加载的库名。然后，模拟器尝试在本地系统上打开指定库，以便将该库的导出表加载到数据库中，并向调用者返回一个适当的库句柄^34 值。当拦截到对 GetProcAddress 的调用时，模拟器会检查栈上的参数以确定正在引用哪个共享库；然后，模拟器解析该库的导出表，以计算所请求函数的正确内存地址，然后将该地址返回给调用者。对 LoadLibraryA 和 GetProcAddress 的调用会记录在 IDA Output 窗口中。

当调用 x86emu 没有内部模拟的函数时，会显示类似于图 21-8 所示的对话框。

在知道正在调用的函数名后，模拟器会查询 IDA 的类型库信息，以获取该函数所需的参数数量和类型。然后，模拟器会深入程序栈，显示传递给该函数的所有参数，以及参数类型和参数的形参名。只有在 IDA 提供类型信息时，才会显示参数类型和名称。该对话框还允许用户指定返回值，并允许指定函数使用的调用约定（此信息可能可从 IDA 获得）。选择 stdcall 调用约定时，用户应指明调用完成后应从栈中移除多少个参数（不是多少字节）。需要此信息是为了让模拟器在模拟函数调用之间保持执行栈的完整性。

34. Windows 库句柄唯一标识 Windows 进程中的库。*库句柄*实际上是库加载到内存时的基地址。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_494_0.png)

*图 21-8：x86emu 库函数对话框*

回到 UPX 去混淆示例，并让模拟器完成导入表重建循环，我们会发现模拟器在 IDA 的 Output 窗口中生成如下输出：

```
x86emu: LoadLibrary called: KERNEL32.DLL (7C800000)
x86emu: GetProcAddress called: ExitProcess (0x7C81CDDA)
x86emu: GetProcAddress called: ExitThread (0x7C80C058)
x86emu: GetProcAddress called: GetCurrentProcess (0x7C80DDF5)
x86emu: GetProcAddress called: GetCurrentThread (0x7C8098EB)
x86emu: GetProcAddress called: GetFileSize (0x7C810A77)
x86emu: GetProcAddress called: GetModuleHandleA (0x7C80B6A1)
x86emu: GetProcAddress called: CloseHandle (0x7C809B47)
```

此输出记录了混淆二进制文件正在加载的库，以及混淆程序正在解析的库内函数。35 以这种方式查找函数地址时，这些地址通常会保存到一个数组中（该数组就是程序的导入表）以供后续使用。

去混淆程序的一个基本问题是，它们缺少通常存在于未混淆二进制文件中的符号表信息。当二进制文件的导入表完整时，IDA 的 PE 加载器会根据该条目在运行时将包含的函数地址所对应的函数名，为导入表中的每个条目命名。遇到混淆二进制文件时，为存储函数地址的每个位置应用函数名会很有用。对于 UPX，列表 21-1 中的以下行展示了每次通过函数查找循环时如何将函数地址保存到内存中：

```
UPX1:00408897        call    dword ptr [esi+8090h] ; GetProcAddress
UPX1:0040889D        or      eax, eax
UPX1:0040889F        jz      short loc_4088A8
```

35. 一旦程序使用 GetProcAddress 找到函数的地址，程序就可以随时使用返回的地址调用该函数。以这种方式查找函数地址消除了在构建时显式链接到这些函数的需要，并减少了静态分析工具（如 dumpbin）可以提取的信息量。
