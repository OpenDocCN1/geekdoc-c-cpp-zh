

这样一个程序还能完成任何有用的工作吗？这里的技术同样多种多样，但归根结底都归结为这样一个事实：程序本身必须加载它所依赖的任何附加库，而一旦库被加载，程序就必须在这些库中定位任何所需的函数。在大多数情况下，这些任务由去混淆存根（stub）在把控制权移交给去混淆后的程序之前完成。最终目标是让程序的导入表被正确初始化，就好像这个过程是由操作系统自己的加载器完成的一样。

对于 Windows 二进制文件，一种简单的做法是使用 LoadLibrary 函数按名称加载所需的库，然后使用 GetProcAddress 函数在每个库中进行函数地址查找。为了使用这些函数，程序必须要么显式链接到它们，要么拥有另一种查找它们的方法。tElock 示例的 Names 列表不包含这两个函数中的任何一个，而这里所示的 UPX 示例的 Names 列表则同时包含两者。

| 地址 | 序号 | 名称 | 库 |
|---|---|---|---|
| 0040908C |  | LoadLibraryA | KERNEL32 |
| 00409090 |  | GetProcAddress | KERNEL32 |
| 00409094 |  | ExitProcess | KERNEL32 |
| 0040909C |  | RegCloseKey | ADVAPI32 |
| 004090A4 |  | atoi | CRTDL |
| 004090AC |  | ExitWindowsEx | USER32 |
| 004090B4 |  | InternetOpenA | WININET |
| 004090BC |  | recv | wsock32 |

负责重建导入表的实际 UPX 代码如清单 21-1 所示。

```asm
UPX1:0040886C loc_40886C:                          ; CODE XREF: start+12E↓j
UPX1:0040886C    mov     eax, [edi]
UPX1:0040886E    or      eax, eax
UPX1:00408870    jz      short loc_4088AE
UPX1:00408872    mov     ebx, [edi+4]
UPX1:00408875    lea     eax, [eax+esi+8000h]
UPX1:0040887C    add     ebx, esi
UPX1:0040887E    push    eax
UPX1:0040887F    add     edi, 8
❶ UPX1:00408882    call    dword ptr [esi+808Ch] ; LoadLibraryA
UPX1:00408888    xchg    eax, ebp
UPX1:00408889 loc_408889:                          ; CODE XREF: start+146↓j
UPX1:00408889    mov     al, [edi]
UPX1:0040888B    inc     edi
UPX1:0040888C    or      al, al
UPX1:0040888E    jz      short loc_40886C
UPX1:00408890    mov     ecx, edi
UPX1:00408892    push    edi
UPX1:00408893    dec     eax
UPX1:00408894    repne scasb
UPX1:00408896    push    ebp
❷ UPX1:00408897    call    dword ptr [esi+8090h] ; GetProcAddress
UPX1:0040889D        or      eax, eax
UPX1:0040889F        jz      short loc_4088A8
❶ UPX1:004088A1      mov     [ebx], eax        ; Save to import table
UPX1:004088A3      add     ebx, 4
UPX1:004088A6      jmp     short loc_408889
```

## 清单 21-1：UPX 中的导入表重建

这个示例包含一个负责调用 LoadLibraryA^16 ❶ 的外层循环，以及一个负责调用 GetProcAddress ❷ 的内层循环。每次成功调用 GetProcAddress 之后，新获取的函数地址都会被存入重建后的导入表 ❸。

这些循环作为 UPX 去混淆存根的最后一部分执行，因为每个函数都接受字符串指针参数，这些参数要么指向库名，要么指向函数名，而相关的字符串被保存在压缩数据区域中，以避免被 strings 工具检测到。因此，在所需的字符串被解压之前，UPX 中的库加载无法发生。

回到 tElock 示例，另一个问题出现了。只有两个导入函数，而且其中没有一个是 LoadLibraryA 或 GetProcAddress，那么 tElock 工具如何执行 UPX 所执行的函数解析任务呢？所有 Windows 进程都依赖 *kernel32.dll*，这意味着它对所有进程都存在于内存中。如果程序能够定位 *kernel32.dll*，就可以遵循一个相对直接的过程来定位该 DLL 中的任何函数，包括 LoadLibraryA 和 GetProcAddress。如前所述，一旦掌握了这两个函数，就可以加载进程所需的任何附加库，并在这些库中定位所有所需的函数。Skape 在他的论文《Understanding Windows Shellcode》^17 中讨论的正是这样做的技术。虽然 tElock 并没有使用 Skape 详述的确切技术，但两者有许多相似之处，其最终效果是掩盖加载和链接过程的细节。如果不仔细跟踪程序的指令，非常容易忽略某个库的加载或某个函数地址的查找。下面这段小代码片段展示了 tElock 试图定位 LoadLibraryA 地址的方式：

```asm
.shzink:0041D1EA        cmp     dword ptr [eax], 64616F4Ch
.shzink:0041D1EA        jnz     short loc_44D226
.shzink:0041D1EC        cmp     dword ptr [eax+4], 7262694Ch
.shzink:0041D1F3        jnz     short loc_44D226
.shzink:0041D1F5        cmp     dword ptr [eax+8], 41797261h
.shzink:0041D1FC        jnz     short loc_44D226
```

- 16. 许多接受字符串参数的 Windows 函数有两个版本：一个接受 ASCII 字符串，另一个接受 Unicode 字符串。这些函数的 ASCII 版本带有 A 后缀，而 Unicode 版本带有 W 后缀。
- 17. 参见 http://www.hick.org/code/skape/papers/win32-shellcode.pdf，特别是第 3 章“Shellcode Basics”和第 3.3 节“Resolving Symbol Addresses”。

可以立即看出，这里连续快速地进行了几次比较。可能不会立即清楚的是这些比较的目的。重新格式化每次比较中使用的操作数，可以稍微揭示这段代码的含义，如下所示：

```asm
.shrink:0041D1E4    cmp    dword ptr [eax], 'daoL'
.shrink:0041D1EA    jnz    short loc_44D226
.shrink:0041D1EC    cmp    dword ptr [eax+4], 'rbil'
.shrink:0041D1F3    jnz    short loc_44D226
.shrink:0041D1F5    cmp    dword ptr [eax+8], 'Ayra'
.shrink:0041D1FC    jnz    short loc_44D226
```

每个十六进制常量实际上是一个由四个字符组成的 ASCII 字符序列，按顺序取出来（回想一下，x86 是小端处理器，我们需要按相反顺序读取这些字符）就拼出了 LoadLibraryA。如果这三次比较都成功，那么 tElock 就定位到了 LoadLibraryA 的导出表条目，再经过几个简短的操作，就能获得该函数的地址，并可用于加载附加库。tElock 的函数查找方法有一个有趣的特点：它对字符串分析有一定的抵抗力，因为直接嵌入在程序指令中的 4 字节常量看起来不像更标准的、以空字符结尾的字符串，因此不会被包含在 IDA 生成的字符串列表中。

对于 UPX 和 tElock 来说，通过仔细分析程序代码来手动重建程序的导入表要容易一些，因为归根结底，它们都包含 ASCII 字符数据，我们可以利用这些数据准确确定正在引用哪些库和哪些函数。Skape 的论文详述了一种在代码中完全不出现字符串的函数解析过程。论文中讨论的基本思想是为你需要解析的每个函数名预先计算一个唯一的哈希^18 值。为了解析每个函数，会在库的导出名称表中进行搜索。表中的每个名称都会被哈希，得到的哈希值与所需函数的预计算哈希值进行比较。如果哈希值匹配，就找到了所需的函数，你可以很容易地在库的导出地址表中找到它的地址。为了静态分析以这种方式混淆的二进制文件，你需要了解每个函数名所使用的哈希算法，并将该算法应用于程序所搜索的库导出的所有名称。手头有了完整的哈希表后，你就能对程序中遇到的每个哈希进行简单的查找，以确定是哪个函数

