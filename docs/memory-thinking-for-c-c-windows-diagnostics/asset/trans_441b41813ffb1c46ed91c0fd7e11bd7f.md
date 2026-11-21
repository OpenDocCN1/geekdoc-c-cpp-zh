

## 可能的错误

- 原始值未改变 ...
- ... 但你想确保
- 你使用了具有隐式引用的语言
- 应改用 const&

```
void func(const MyStruct ms)       void func(const MyStruct& ms)
{ ms.field = 0; }                  { ms.field = 0; }

func(myStruct);                    func(myStruct);
```

如果你来自使用隐式引用的语言，可能会不小心省略 &：

```
void func(const MyStruct ms)       void func(const MyStruct& ms)
{ ms.field = 0; }                  { ms.field = 0; }

func(myStruct);                    func(myStruct);
```

![](img/3e403d4843226f5247dd4390b24d8e91_178_0.png)

函数重载允许为参数数量和类型不同的函数重用相同的函数名。

cvdump

https://github.com/microsoft/microsoft-pdb

代码示例：

```cpp
int foo (int i);
int foo (int i, int j);
int foo (long &rl);
```

## 不可变对象

```cpp
struct MyStruct
{
    MyStruct(int _field) : field{_field} { }
    int get() const { return field; }
    void set(int newval) { field = newval; }
private:
    int field;
} myStruct(1);
const MyStruct& myCStruct{myStruct};
myCStruct.get();
myCStruct.set(2);
```

如果你有 const 对象，只允许调用定义中带有 const 说明符的方法。

代码示例：

```cpp
struct MyStruct
{
    MyStruct(int _field) : field{_field} { }
    int get() const { return field; }
    void set(int newval) { field = newval; }
private:
    int field;
} myStruct(1);
const MyStruct& myCStruct{myStruct};
myCStruct.get();
myCStruct.set(2);
```

## 静态结构体函数

```cpp
// multithreading issues are ignored here
struct MyStruct
{
    MyStruct(int _field) : field{_field} { ++count; }
    int get() const { return field; }
    void set(int newval) { field = newval; }
    static auto get_count()
    {
        field++;
        return count;
    };

private:
    int field;
    inline static unsigned count{0};
} myStruct1(1), myStruct2(2);

MyStruct::get_count();
assert(myStruct1.get_count() == myStruct2.get_count());
© 2021 Heiko Jugeler / Nico Josuttis
```

静态结构体函数只允许访问对象间共享的静态结构体字段：

```cpp
// multithreading issues are ignored here
struct MyStruct
{
    MyStruct(int _field) : field{_field} { ++count; }
    int get() const { return field; }
    void set(int newval) { field = newval; }
    static auto get_count()
    {
        field++;
        return count;
    };

private:
    int field;
    inline static unsigned count{0};
} myStruct1(1), myStruct2(2);

MyStruct::get_count();
assert(myStruct1.get_count() == myStruct2.get_count());
```

### Lambda 表达式

- 插曲：必要的 x64 反汇编
- 未命名函数对象
- 函数参数
- 可选捕获上下文
- 返回值

在讨论 C++11 引入的 Lambda 表达式及其内部机制之前，我们先简要了解一下基本的 x64 反汇编。

## x64 CPU 寄存器

- RAX > EAX > AX ≡ (AH, AL)   RAX 64位   EAX 32位
- ALU: RAX, RDX
- 计数器: RCX
- 内存复制: RSI (源), RDI (目标)
- 堆栈: RSP
- 下一条指令: RIP
- 新增: R8 – R15, Rx(D|W|B)

存在熟悉的 32 位 CPU 寄存器名称，例如 EAX，它们被扩展为 64 位名称，例如 RAX。其中大多数传统上是专用的，例如 ALU、计数器和内存复制寄存器。虽然现在它们都可以用作通用寄存器。当然，还有栈指针 RSP，它还承担帧指针的角色，也用于寻址局部变量和保存的参数。它可用于堆栈重建。在 Microsoft 编译器代码生成实现中，RBP 也用作通用寄存器。每次函数调用时，指令指针 RIP 都会保存在堆栈内存区域中，然后在从被调用函数返回时恢复。此外，x64 平台还具有另外八个通用寄存器，从 R8 到 R15。

### 指令和寄存器

```
⊙ Opcode DST, SRC

⊙ Examples:

mov rax, 10h             ; RAX ← 0x10
mov r13, rdx             ; R13 ← RDX
add r10, 10h             ; R10 ← R10 + 0x10
imul edx, ecx            ; EDX ← EDX * ECX
call rdx                 ; RDX already contains
                         ;   the address of func (&func)
                         ; PUSH RIP; &func → RIP
sub rsp, 30h             ; RSP ← RSP-0x30
                         ; make room for local variables
```

此幻灯片展示了涉及寄存器操作的 CPU 指令示例，例如移动值和进行算术运算。操作数的方向与 AT&T x64 反汇编风格相反，如果你习惯于 Linux 上默认的 GDB 反汇编。

![](img/3e403d4843226f5247dd4390b24d8e91_184_0.png)

在查看内存操作之前，让我们看一下内存寻址的图形表示，为简单起见，我使用 64 位（或 8 字节）内存单元。线程堆栈只是其他内存区域，因此可以使用任何其他寄存器而非 RSP。请注意，堆栈向低地址方向增长，因此要访问之前压入的值，需要从 RSP 使用正偏移量。

![](img/3e403d4843226f5247dd4390b24d8e91_185_0.png)

在此，每个内存单元为 8 位（或一个字节）。当我们有一个指向内存的寄存器，并希望处理该地址处的值时，需要指定要处理的内存单元大小，例如，如果要处理字节，则使用 BYTE PTR；如果要处理 32 位双字，则使用 DWORD PTR；如果要处理 64 位四字，则使用 QWORD PTR。还有用于 16 位值的 WORD PTR。此表示法与 Linux GDB 不同，后者具有字节、半字、字和双字。

## 内存加载指令

- 操作码 DST, PTR [SRC+偏移量]
- 操作码 DST

示例：

```
mov rax, qword ptr [rsp+10h] ; RAX ←
mov ecx, dword ptr [28] ; ECX ←
pop rdi ; RDI ←
lea r8, [rsp+20h] ; R8 ←
```

常量被编码在指令中，但如果我们需要任意值，必须从内存中获取。方括号显示相对于某个寄存器中存储的地址的内存访问。

### 内存存储指令

- 操作码 PTR [DST+偏移量], SRC
- 操作码 DST|SRC

示例：

```cpp
mov qword ptr [rbp-20h], rcx ; 64-bit value at address RBP-0x20
mov byte ptr [9], 1 ; 8-bit value at address 9
push rsi ; RSP = RSP - 8
inc dword ptr [rcx] ; 32-bit value at address RCX
```

存储与加载类似。

## 控制流指令

- 操作码 DST
- 操作码 PTR [DST]

示例：

```cpp
jmp 0x007f7f69ef2f008 ; RIP ← 0x7f6f9ef2f008
(goto 0x7f6f9ef2f008)
jmp qword ptr [rax+0x10] ; RIP ← value at address RAX+0x10
call 0x007f7f69ef2f008 ; RSP ← 8
0x007f7f69ef2f1057: ; value at address RSP ← 0x7f7f69ef2f1057
; RIP ← 0x7f6f9ef2f1040
; (goto 0x7f6f9ef2f1040)
```

Goto（无条件跳转）通过 JMP 指令实现。函数调用通过 CALL 指令实现。对于条件分支，请参阅官方 Intel 文档。我们在练习中不使用这些指令。

## 函数参数

- foo(...);
- 从右到左 PUSH (x86)
- 从左到右 RCX, RDX, R8, R9, 堆栈 (x64)

在 x86 32 位平台上，C 和 C++ 函数参数从右到左压入堆栈。在 x64 平台上，从左到右的前 4 个参数被移动到 CPU 寄存器，其余参数通过堆栈位置传递。

### 结构体函数参数

- ECX (x86) / RCX (x64)

隐式结构体对象内存地址 (::myStruct)

- 从右到左 PUSH (x86) / RDX, R8, R9, 堆栈 (x64)

结构体函数参数 (MyStruct::foo(...));

当调用对象结构体非静态成员函数时，第一个参数是隐式的。它是一个对象地址，用于帮助方法区分相同结构体类型的对象并引用正确字段的内存。其余参数按常规传递。

