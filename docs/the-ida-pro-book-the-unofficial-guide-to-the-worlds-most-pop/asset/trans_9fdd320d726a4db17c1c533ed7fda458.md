
预先计算好的，并在编译后的代码中表现为指向结构体的固定偏移，看起来几乎与使用常量索引的数组引用完全相同。

## 全局分配的结构体

与全局分配的数组一样，全局分配的结构体的地址在编译时即已知。这使得编译器能够在编译时计算出结构体每个成员的地址，从而无需在运行时进行任何运算。考虑下面这个访问全局分配结构体的程序：

```c
struct ch8_struct global_struct;

int main() {
  global_struct.field1 = 10;
  global_struct.field2 = 20;
  global_struct.field3 = 30;
  global_struct.field4 = 40;
  global_struct.field5 = 50.0;
}
```

如果该程序使用默认的结构体对齐选项进行编译，那么反汇编时我们大概会看到如下内容：

```
.text:00401000 _main          proc near
.text:00401000                push    ebp
.text:00401001                mov     ebp, esp
.text:00401003                mov     dword_40EA60, 10
.text:0040100D                mov     word_40EA64, 20
.text:00401016                mov     byte_40EA68, 30
.text:0040101D                mov     dword_40EA68, 40
.text:00401027                fld     ds:dbl_40B128
.text:0040102D                fstp    dbl_40EA70
.text:00401033                xor     eax, eax
.text:00401035                pop     ebp
.text:00401036                ret
.text:00401036 _main           endp
```

这段反汇编代码中完全没有任何用于访问结构体成员的运算，而且在没有源代码的情况下，根本无法确定性地断言这里使用了结构体。由于编译器已在编译时完成了所有的偏移计算，这个程序看起来像是引用了五个全局变量，而不是单个结构体中的五个字段。你应该能注意到它与前面关于使用常量索引的全局分配数组的示例之间的相似之处。

## 栈上分配的结构体

与栈上分配的数组（见第 132 页）一样，仅凭栈布局同样很难识别出栈上分配的结构体。将前面的程序改为使用在 main 中声明的栈上分配结构体，会得到如下反汇编结果：

```
.text:00401000 _main           proc near
.text:00401000
.text:00401000 var_18          = dword ptr -18h
.text:00401000 var_14          = word ptr -14h
.text:00401000 var_12          = byte ptr -12h
.text:00401000 var_10          = dword ptr -10h
.text:00401000 var_8           = qword ptr -8
.text:00401000
.text:00401000                 push    ebp
.text:00401001                 mov     ebp, esp
.text:00401003                 sub     esp, 18h
.text:00401006                 mov     [ebp+var_18], 10
.text:0040100A                 mov     [ebp+var_14], 20
.text:00401013                 mov     [ebp+var_12], 30
.text:00401017                 mov     [ebp+var_10], 40
.text:0040101E                 fld     ds:dbl_408128
.text:00401024                 fstp    [ebp+var_8]
.text:00401027                 xor     eax, eax
.text:00401029                 mov     esp, ebp
.text:0040102B                 pop     ebp
.text:0040102C                 retn
.text:0040102C _main           endp
```

同样，这里没有执行任何运算来访问结构体的字段，因为编译器可以在编译时确定每个字段在栈帧内的相对偏移。在这种情况下，我们看到的仍然是那种可能产生误导的画面：似乎使用了五个独立的变量，而不是一个恰好包含五个不同字段的变量。实际上，var_18 应当是一个 24 字节结构体的起始位置，而其他每个变量都应以某种方式加以标注，以反映它们是该结构体内字段这一事实。

## 堆上分配的结构体

事实证明，堆上分配的结构体在揭示结构体大小及其字段布局方面要清晰得多。当结构体在程序堆中分配时，编译器别无选择，只能在每次访问字段时生成代码来计算结构体内的正确偏移。这是由于结构体的地址在编译时未知。对于全局分配的结构体，编译器能够计算出一个固定的起始地址；对于栈上分配的结构体，编译器可以计算出结构体起始位置与所在栈帧的帧指针之间的固定关系。而当结构体在堆中分配时，编译器所能获得的、与该结构体相关的唯一引用就是指向结构体起始地址的指针。

再次修改我们的结构体示例，使其使用堆上分配的结构体，得到如下反汇编结果。与第 134 页的堆分配数组示例类似，我们在 main 中声明一个指针，并将一块足够容纳该结构体的内存块的地址赋给它：

```
.text:00401000 _main           proc near
.text:00401000
.text:00401000 heap_struct     = dword ptr -4
.text:00401000
.text:00401000                 push    ebp
.text:00401001                 mov     ebp, esp
.text:00401003                 push    ecx
.text:00401004 ❶               push    24              ; size_t
.text:00401006                 call    _malloc
.text:0040100B                 add     esp, 4
.text:0040100E                 mov     [ebp+heap_struct], eax
.text:00401011                 mov     eax, [ebp+heap_struct]
.text:00401014 ❷               mov     dword ptr [eax], 10
.text:0040101A                 mov     ecx, [ebp+heap_struct]
.text:0040101D ❸               mov     word ptr [ecx+4], 20
.text:00401023                 mov     edx, [ebp+heap_struct]
.text:00401026 ❹               mov     byte ptr [edx+6], 30
.text:0040102A                 mov     eax, [ebp+heap_struct]
.text:0040102D ❺               mov     dword ptr [eax+8], 40
.text:00401034                 mov     ecx, [ebp+heap_struct]
.text:00401037                 fld     ds:dbl_40B128
.text:0040103D ❻               fstp    qword ptr [ecx+10h]
.text:00401040                 xor     eax, eax
.text:00401042                 mov     esp, ebp
.text:00401044                 pop     ebp
.text:00401045                 retn
.text:00401045 _main           endp
```

在这个示例中，与全局分配和栈上分配的结构体示例不同，我们能够辨别出结构体的确切大小和布局。根据向 malloc ❶ 请求的内存数量，可以推断出结构体大小为 24 字节。该结构体在标注的偏移处包含以下字段：

-   偏移 0 处的一个 4 字节（dword）字段 ❷
-   偏移 4 处的一个 2 字节（word）字段 ❸
-   偏移 6 处的一个 1 字节字段 ❹
-   偏移 8 处的一个 4 字节（dword）字段 ❺
-   偏移 16（10h）处的一个 8 字节（qword）字段 ❻

根据所使用的浮点指令，我们还能进一步推断出该 qword 字段实际上是一个 double。同一程序在编译时采用 1 字节对齐来紧凑排列结构体，则得到如下反汇编结果：

```
.text:00401000 _main           proc near
.text:00401000
.text:00401000 heap_struct     = dword ptr -4
.text:00401000
.text:00401000                 push    ebp
.text:00401001                 mov     ebp, esp
.text:00401003                 push    ecx
.text:00401004                 push    19              ; size_t
.text:00401006                 call    _malloc
.text:0040100B                 add     esp, 4
.text:0040100E                 mov     [ebp+heap_struct], eax
.text:00401011                 mov     eax, [ebp+heap_struct]
.text:00401014                 mov     dword ptr [eax], 10
.text:0040101A                 mov     ecx, [ebp+heap_struct]
.text:0040101D                 mov     word ptr [ecx+4], 20
.text:00401023                 mov     edx, [ebp+heap_struct]
.text:00401026                 mov     byte ptr [edx+6], 30
.text:0040102A                 mov     eax, [ebp+heap_struct]
.text:0040102D                 mov     dword ptr [eax+7], 40
.text:00401034                 mov     ecx, [ebp+heap_struct]
.text:00401037                 fld     ds:dbl_408128
.text:0040103D                 fstp    qword ptr [ecx+0Bh]
.text:00401040                 xor     eax, eax
.text:00401042                 mov     esp, ebp
.text:00401044                 pop     ebp
.text:00401045                 retn
.text:00401045 _main           endp
```

程序的唯一变化是结构体尺寸变小了（现在是 19 字节），以及为适配每个字段的重新对齐而调整后的偏移。

无论编译程序时采用何种对齐方式，查找在程序堆中分配和操作的 结构体都是确定给定数据结构的大小和布局的最快方法。不过，请记住，许多函数并不会好心地立即访问结构体的每个成员来帮助你理解其布局。相反，你可能需要跟踪指向该结构体的指针的使用情况，并记录每次解引用该指针时所使用的偏移。通过这种方式，你最终能够拼凑出结构体的完整布局。

## 结构体数组

一些程序员会说，复合数据结构的妙处在于，它允许你通过把较小的结构体嵌套进较大的结构体中来构建任意复杂的结构。除了其他可能性之外，这种能力还支持结构体数组、结构体嵌套结构体，以及结构体
