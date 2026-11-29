
header 有两种做法：(1) 为 MS-DOS 头中的每个字段定义适当大小的数据值，或者 (2) 使用 IDA 的结构创建功能，按照 PE 文件规范定义并应用一个 IMAGE_DOS_HEADER 结构。³ 采用后一种方法将得到如下修改后的显示：

```
seg000:00000000  dw 5A4Dh          ; e_magic
seg000:00000000  dw 90h           ; e_cblp
seg000:00000000  dw 3             ; e_cp
seg000:00000000  dw 0             ; e_crlc
seg000:00000000  dw 4             ; e_cparhdr
seg000:00000000  dw 0             ; e_minalloc
seg000:00000000  dw 0FFFFh        ; e_maxalloc
seg000:00000000  dw 0             ; e_ss
seg000:00000000  dw 0B8h          ; e_sp
seg000:00000000  dw 0             ; e_csum
seg000:00000000  dw 0             ; e_ip
seg000:00000000  dw 0             ; e_cs
seg000:00000000  dw 40h           ; e_lfarlc
seg000:00000000  dw 4 dup(0)      ; e_ovno
seg000:00000000  dw 0             ; e_res
seg000:00000000  dw 4             ; e_oemid
seg000:00000000  dw 0             ; e_oeminfo
seg000:00000000  dw 0A4h dup(0)   ; e_res2
seg000:00000000  dd 80h           ; e_lfanew
```

e_lfanew 字段①的值为 80h，表明 PE 头应位于数据库中偏移 80h（128 字节）处。检查偏移 80h 处的字节，应当能看到 PE 头的魔数 4550h（PE），并使我们能够（基于我们对 PE 规范的研读）构建并在数据库偏移 80h 处应用一个 IMAGE_NT_HEADERS 结构。生成的 IDA 列表的一部分可能如下所示：

```
seg000:00000080  dd 4550h            ; Signature
seg000:00000080  dw 14Ch             ; FileHeader.Machine
seg000:00000080  dw 4               ; FileHeader.NumberOfSections
seg000:00000080  dd 47826AB4h       ; FileHeader.TimeDateStamp
seg000:00000080  dd 0E0h            ; FileHeader.PointerToSymbolTable
seg000:00000080  dd 0FBh            ; FileHeader.NumberOfSymbols
seg000:00000080  dw 0E0h            ; FileHeader.SizeOfOptionalHeader
seg000:00000080  dw 307h            ; FileHeader.Characteristics
seg000:00000080  dw 108h            ; OptionalHeader.Magic
seg000:00000080  db 2               ; OptionalHeader.MajorLinkerVersion
seg000:00000080  db 38h            ; OptionalHeader.MinorLinkerVersion
seg000:00000080  dd 600h            ; OptionalHeader.SizeOfCode
seg000:00000080  dd 400h            ; OptionalHeader.SizeOfInitializedData
seg000:00000080  dd 200h            ; OptionalHeader.SizeOfUninitializedData
seg000:00000080  dd 1000h           ; OptionalHeader.AddressOfEntryPoint
seg000:00000080  dd 1000h           ; OptionalHeader.BaseOfCode
seg000:00000080  dd 0               ; OptionalHeader.BaseOfData
seg000:00000080  dd 400000h         ; OptionalHeader.ImageBase
seg000:00000080  dd 1000h           ; OptionalHeader.SectionAlignment
seg000:00000080  dd 200h            ; OptionalHeader.FileAlignment
```

前面的列表和讨论与第 8 章中对 MS-DOS 和 PE 头结构的探索有许多相似之处。不过，在本例中，文件被加载到 IDA 时并没有 PE 加载器的帮助；而且与第 8 章中它们只是引发好奇的对象不同，这里的头结构对于成功理解数据库的其余部分至关重要。

此时，我们已经揭示出若干有趣的信息，它们将帮助我们进一步细化数据库布局。首先，PE 头中的 Machine ❶ 字段指示该文件所针对的目标 CPU 类型。在本例中，值 14ch 表明该文件用于 x86 类型的处理器。如果机器类型是其他值，例如 160h（ARM），我们实际上需要关闭数据库并重新开始分析，确保在初始加载对话框中选择正确的处理器类型。数据库一旦加载完成，就无法再更改该数据库所使用的处理器类型。

ImageBase ❷ 字段指示已加载文件映像的基虚拟地址。利用这一信息，我们终于可以开始把一些虚拟地址信息纳入数据库。使用 Edit ▶ Segments ▶ Rebase Program 菜单选项，我们可以为程序的第一个段指定新的基地址，如图 18-2 所示。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_376_0.png)

图 18-2：为程序指定新的基地址

在当前示例中，只存在一个段，因为当文件以二进制模式加载时，IDA 只创建一个段来容纳整个文件。对话框中显示的两个复选框选项分别决定 IDA 在移动段时如何处理重定位条目，以及 IDA 是否应移动数据库中存在的每一个段。对于以二进制模式加载的文件，IDA 不会知道任何重定位信息。同样，由于程序中只有一个段，整个映像将默认被重定位（rebase）。

AddressOfEntryPoint ❸ 字段指定程序入口点的相对虚拟地址（RVA）。RVA 是相对于程序基虚拟地址的偏移量，而程序入口点表示程序中将要被执行的第 一条指令的地址。在本例中，入口点 RVA 为 1000h，表明程序将从虚拟地址 401000h（400000h + 1000h）开始执行。这是一条重要的信息，因为它首次提示了我们应在数据库中的何处开始查找代码。不过，在此之前，我们需要把数据库的其余部分正确映射到相应的虚拟地址。

PE 格式使用节（section）来描述文件内容到内存范围的映射。通过解析文件中每个节的节头，我们可以完成数据库基本的虚拟内存布局。NumberOfSections 6 字段指示 PE 文件中所包含的节的数量；在本例中有四个。再次查阅 PE 规范，我们会了解到，一个节头结构数组紧跟在 IMAGE_NT_HEADERS 结构之后。数组中的各个元素是 IMAGE_SECTION_HEADER 结构，我们可以在 IDA 的 Structures 窗口中定义它，并（在本例中应用四次）应用到 IMAGE_NT_HEADERS 结构之后的字节上。

在讨论节的创建之前，还有两个值得指出的字段是 FileAlignment 6 和 SectionAlignment 7。这两个字段分别指示每个节的数据在文件中如何对齐⁴，以及同样的数据在映射到内存时如何对齐。在我们的示例中，每个节在文件内按 200h 字节偏移对齐；然而，当加载到内存中时，这些相同的节将按 1000h 的倍数的地址对齐。较小的 FileAlignment 值提供了一种在可执行映像存储于文件中时节省空间的方法，而较大的 SectionAlignment 值通常与操作系统的虚拟内存页大小相对应。理解节是如何对齐的，可以帮助我们在数据库中手动创建节时避免错误。

在为每个节头建立结构之后，我们终于有足够的信息开始在数据库中创建额外的段。将 IMAGE_SECTION_HEADER 模板应用到紧跟在 IMAGE_NT_HEADERS 结构之后的字节上，便得到第一个节头，并在我们的示例数据库中显示出如下数据：

```
seg000:00400178    db  '.text',0,0,0        ; Name
seg000:00400178    dd  440h                 ; VirtualSize
seg000:00400178    dd  1000h                ; VirtualAddress
seg000:00400178    dd  600h                 ; SizeOfRawData
seg000:00400178    dd  400h                 ; PointerToRawData
seg000:00400178    dd  0                    ; PointerToRelocations
seg000:00400178    dd  0                    ; PointerToLinenumbers
seg000:00400178    dw  0                    ; NumberOfRelocations
seg000:00400178    dw  0                    ; NumberOfLinenumbers
seg000:00400178    dd  60000020h            ; Characteristics
```

4. 对齐描述一块数据的起始地址或偏移。该地址或偏移必须是对齐值的整数倍。例如，当数据按 200h（512）字节边界对齐时，它必须从一个能被 200h 整除的地址（或偏移）开始。

