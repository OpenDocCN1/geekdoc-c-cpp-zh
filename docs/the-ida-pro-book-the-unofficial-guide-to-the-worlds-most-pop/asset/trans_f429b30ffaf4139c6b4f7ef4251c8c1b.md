
当前帧指针指向旧帧指针这一事实。在利用 EBP 作为帧指针的 x86 程序中，以下代码表示一个典型的函数尾声：

```
mov    esp, ebp        ; clears local variables by resetting esp
pop    ebp             ; restore the caller's value of ebp
ret                    ; pop return address to return to the caller
```

这种操作非常常见，因此 x86 架构提供了 leave 指令，作为完成相同任务的简写方式。

```
leave                  ; copies ebp to esp AND then pops into ebp
ret                    ; pop return address to return to the caller
```

虽然其他处理器架构所使用的寄存器和指令名称肯定会有所不同，但构建栈帧的基本过程将保持不变。无论采用哪种架构，你都需要熟悉典型的函数序言和函数尾声序列，以便能够快速转到分析函数内部更有趣的代码。

### IDA 栈视图

栈帧显然是一个运行时概念：没有栈和正在运行的程序，栈帧就不可能存在。虽然这是事实，但这并不意味着你在使用 IDA 等工具进行静态分析时应该忽略栈帧的概念。为每个函数设置栈帧所需的全部代码都存在于二进制文件中。通过仔细分析这些代码，即使函数没有运行，我们也能够详细了解任何函数的栈帧结构。事实上，IDA 的一些最复杂的分析正是专门用于确定 IDA 反汇编的每个函数的栈帧布局。在初始分析期间，IDA 会不遗余力地跟踪函数执行过程中栈指针的行为，记录每一次 push 或 pop 操作，以及任何可能改变栈指针的算术运算，例如加上或减去常量值。此分析的首要目标是确定分配给函数栈帧的局部变量区域的确切大小。其他目标包括确定给定函数中是否使用了专用帧指针（例如，通过识别 push ebp/mov ebp, esp 序列），以及识别对函数栈帧内变量的所有内存引用。例如，如果 IDA 在 demo_stack_frame 函数体中注意到以下指令

```
mov    eax, [ebp-8]
```

它会理解到函数的第一个参数（此例中为 a）正被加载到 EAX 寄存器中（参见图 6-4）。通过对栈帧结构的仔细分析，IDA 可以区分访问函数参数的内存引用（位于保存的返回地址下方）和访问局部变量的引用（位于保存的返回地址上方）。IDA 还会进一步确定栈帧内哪些内存位置被直接引用。例如，尽管图 6-4 中的栈帧大小为 96 字节，但我们可能看到被引用的变量只有七个（四个局部变量和三个参数）。

理解函数的行为往往归结为理解该函数所操作的数据类型。阅读反汇编列表时，你最先能够用来理解函数所操作数据的机会之一，就是查看该函数栈帧的细分情况。IDA 为任何函数的栈帧提供两种视图：摘要视图和详细视图。为了理解这两种视图，我们将参考以下使用 gcc 编译的 demo_stack_frame 版本。

```
void demo_stack_frame(int a, int b, int c) {
    int x = c;
    char buffer[64];
    int y = b;
    int z = 10;
    buffer[0] = 'A';
    bar(z, y);
}
```

在此示例中，局部变量 x 和 y 分别由参数 c 和 b 初始化。局部变量 z 被初始化为常量值 10，而名为 buffer 的 64 字节局部数组的第一个字符被初始化为字母 'A'。该函数对应的 IDA 反汇编如下所示。

```
.text:00401090 ; ---------------- S U B R O U T I N E ----------------
.text:00401090
.text:00401090 ; Attributes: BP-based frame
.text:00401090
.text:00401090 demo_stack_frame proc near ; CODE XREF: sub_4010C1+41↓p
.text:00401090
.text:00401090 var_60        = dword ptr -60h
.text:00401090 var_5C        = dword ptr -5Ch
.text:00401090 var_58        = byte ptr -58h
.text:00401090 var_C         = dword ptr -0Ch
.text:00401090 arg_4         = dword ptr  0Ch
.text:00401090 arg_8         = dword ptr  10h
.text:00401090
.text:00401090                 push    ebp
.text:00401091                 mov     ebp, esp
.text:00401093                 sub     esp, 78h
.text:00401096                 mov     eax, [ebp+arg_8]
.text:00401099                    mov     [ebp+var_C], eax
.text:0040109C                    mov     eax, [ebp+arg_4]
.text:0040109F                    mov     [ebp+var_5C], eax
.text:004010A2                    mov     [ebp+var_60], 0Ah
.text:004010A9                    mov     [ebp+var_58], 41h
.text:004010AD                    mov     eax, [ebp+var_5C]
.text:004010B0                    mov     [esp+4], eax
.text:004010B4                    mov     eax, [ebp+var_60]
.text:004010B7                    mov     [esp], eax
.text:004010BA                    call    bar
.text:004010BF                    leave
.text:004010C0                    ret
.text:004010C0 demo_stack_frame endp
```

当我们开始熟悉 IDA 的反汇编表示法时，这段列表中有许多要点需要说明。我们从 1 处开始，注意到 IDA 基于对函数序言的分析，认为该函数使用 EBP 寄存器作为帧指针。在 2 处我们得知，gcc 在栈帧中分配了 120 字节（78h 等于 120）的局部变量空间。这包括 3 处为向 bar 传递两个参数而使用的 8 字节，但它仍然远大于我们之前估计的 76 字节，这表明编译器有时会用额外字节填充局部变量空间，以确保栈帧内的特定对齐。从 4 处开始，IDA 提供了一个摘要栈视图，列出栈帧内每个被直接引用的变量，以及变量的大小和相对于帧指针的偏移距离。

IDA 根据变量相对于保存的返回地址的位置为变量分配名称。局部变量位于保存的返回地址上方，而函数参数位于保存的返回地址下方。局部变量名称由 var_ 前缀与一个十六进制后缀组合而成，该后缀表示变量位于保存的帧指针上方的距离（以字节为单位）。在此例中，局部变量 var_C 是一个 4 字节（dword）变量，位于保存的帧指针上方 12 字节处（[ebp-0ch]）。函数参数名称由 arg_ 前缀与一个十六进制后缀组合生成，该后缀表示相对于最顶部参数的距离。因此，最顶部的 4 字节参数将被命名为 arg_0，而后续参数将依次命名为 arg_4、arg_8、arg_C，依此类推。在这个特定示例中，arg_0 未被列出，因为该函数没有使用参数 a。由于 IDA 未能找到对 [ebp+8]（第一个参数的位置）的任何内存引用，因此 arg_0 未列在摘要栈视图中。快速浏览摘要栈视图可以发现，有许多栈位置 IDA 未能命名，因为程序代码中不存在对这些位置的直接引用。

> 注意：IDA 会自动生成名称的栈变量，仅限于函数内被直接引用的那些变量。

IDA 的反汇编列表与我们之前进行的栈帧分析之间的一个重要区别在于，在反汇编列表中任何地方都看不到类似 [ebp-12] 的内存引用。相反，
