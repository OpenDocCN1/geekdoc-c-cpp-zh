

## 已弃用/已移除的旧 auto_ptr

C++11 之前的旧标准库中包含一种名为 auto_ptr 的基本智能指针实现。不幸的是，auto_ptr 存在一些严重缺陷。其中一个缺陷是，当在标准库容器（如 vector）中使用时，它无法正确工作。C++11 和 C++14 正式弃用了 auto_ptr，而 C++17 最终将其完全移除。它已被 unique_ptr 和 shared_ptr 取代。此处提及 auto_ptr 是为了确保你了解它，并确保你永远不要使用它。

> WARNING Do not use the old auto_ptr smart pointer anymore. Instead, use unique_ptr or shared_ptr!

## 常见内存陷阱

很难准确指出会导致内存相关错误的确切情况。每个内存泄漏或错误指针都有其自身的细微差别。解决内存问题没有万能药，但存在几类常见问题，以及一些可用于检测和解决这些问题的工具。

### 字符串分配不足

C 风格字符串最常见的问题是分配不足。在大多数情况下，这发生在程序员未能为尾部的 '\0' 哨兵字符分配额外字符时。当程序员假设某个固定最大大小时，也会发生字符串分配不足的情况。基本的内置 C 风格字符串函数不遵循固定大小——它们会欣然将字符串末尾之后的数据写入未探索的内存。

以下代码演示了分配不足。它从网络连接读取数据并将其放入 C 风格字符串中。之所以使用循环，是因为网络连接每次只接收少量数据。在每次循环中，会调用 getMoreData()，它返回指向动态分配内存的指针。当 getMoreData() 返回 nullptr 时，表示所有数据均已接收。strcpy() 是一个 C 函数，它将作为第二个参数给出的 C 风格字符串连接到作为第一个参数给出的 C 风格字符串末尾。它期望目标缓冲区足够大。

```
char buffer[1024] = {0}; // Allocate a whole bunch of memory.
while (true) {
    char* nextChunk = getMoreData();
    if (nextChunk == nullptr) {
        break;
    } else {
        strcat(buffer, nextChunk); // BUG! No guarantees against buffer overrun!
        delete [] nextChunk;
    }
}
```

解决可能的分配不足问题有三种方法。按偏好递减顺序，如下所示：

- 1. 使用 C++ 风格字符串，它们会替你处理连接相关的内存。
- 2. 与其将缓冲区作为全局变量或在栈上分配，不如在堆上分配。当剩余空间不足时，分配一个足够大的新缓冲区，至少能容纳当前内容加上新块，将原始缓冲区复制到新缓冲区，追加新内容，并删除原始缓冲区。
- 3. 创建一个 getMoreData() 的版本，它接受最大计数（包括 '\0' 字符）并返回不超过该数量的字符；然后跟踪缓冲区中剩余空间的大小和当前位置。

### 访问越界内存

本章前面你读到，由于指针只是一个内存地址，因此有可能拥有一个指向内存中随机位置的指针。这种情况很容易发生。例如，考虑一个不知何故丢失了 '\0' 终止字符的 C 风格字符串。以下函数会将字符串填充为全 'm' 字符，它会继续在字符串之后的内存内容中填充 'm'：

```
void fillWithM(char* inStr)
{
    int i = 0;
    while (inStr[i] != '\0') {
        inStr[i] = 'm';
        i++;
    }
}
```

如果将未正确终止的字符串传递给此函数，迟早会覆盖内存的重要部分并导致程序崩溃。考虑一下如果程序中对象关联的内存突然被 'm' 覆盖会发生什么。那可不是什么好景象！

导致写入数组末尾之后内存的错误通常被称为缓冲区溢出错误。这些错误已被多种高知名度的恶意软件（如病毒和蠕虫）利用。狡猾的黑客可以利用覆盖内存部分内容的能力，将代码注入正在运行的程序。

许多内存检查工具可以检测缓冲区溢出。此外，使用 C++ 字符串和 vector 等高级构造有助于防止与向 C 风格字符串和数组写入相关的众多错误。

> WARNING Avoid using old C-style strings and arrays that offer no protection whatsoever. Instead, use modern and safe constructs like C++ strings and vectors that manage all their memory for you.

### 内存泄漏

查找和修复内存泄漏可能是 C 或 C++ 编程中最令人沮丧的部分之一。你的程序终于可以工作，并且似乎给出了正确的结果。然后，你开始注意到程序在运行时会吞噬越来越多的内存。你的程序存在内存泄漏。使用智能指针来避免内存泄漏是解决问题的一个良好首要方法。

内存泄漏发生在你分配内存却忽略释放它时。起初，这听起来像是粗心编程的结果，本可以轻易避免。毕竟，如果你编写的每个类中每个 new 都有对应的 delete，就不应该有内存泄漏，对吧？实际上，情况并非总是如此。在以下代码中，Simple 类被正确地编写以释放其分配的任何内存。

当调用 doSomething() 时，outSimplePtr 指针会被更改为另一个 Simple 对象，而不删除旧对象，以演示内存泄漏。一旦你丢失了对对象的指针，就几乎不可能删除它。

```
class Simple
{
public:
    Simple() { mIntPtr = new int(); }
    ~Simple() { delete mIntPtr; }
    void setValue(int value) { *mIntPtr = value; }
private:
    int* mIntPtr;
};

void doSomething(Simple*& outSimplePtr)
{
    outSimplePtr = new Simple(); // BUG! Doesn't delete the original.
}

int main()
{
    Simple* simplePtr = new Simple(); // Allocate a Simple object.
    doSomething(simplePtr);
    delete simplePtr; // Only cleans up the second object.
    return 0;
}
```

> WARNING Keep in mind that this code is only for demonstration purposes! In production-quality code, you should make mIntPtr and simplePtr unique_ptrs, and make outSimplePtr a reference to a unique_ptr.

在类似前面示例的情况下，内存泄漏可能源于程序员之间沟通不畅或代码文档不足。doSomething() 的调用者可能没有意识到变量是按引用传递的，因此没有理由期望指针会被重新赋值。如果他们确实注意到参数是指针的非 const 引用，他们可能怀疑发生了奇怪的事情，但 doSomething() 周围没有注释来解释这种行为。

### 在 Windows 上使用 Visual C++ 查找和修复内存泄漏

内存泄漏很难追踪，因为你无法轻易查看内存并查看哪些对象未被使用以及它们最初在哪里分配。但是，有些程序可以为你完成此操作。内存泄漏检测工具范围从昂贵的专业软件包到免费可下载的工具。如果你使用 Microsoft Visual C++，其调试库内置了内存泄漏检测支持。除非你创建 MFC 项目，否则此内存泄漏检测默认未启用。要在其他项目中启用它，你需要从在代码开头包含以下三行开始：

```
#define _CRTDBG_MAP_ALLOC
#include <stdlib.h>
#include <crtdbg.h>
```

这些行应按所示的精确顺序排列。接下来，你需要按如下方式重新定义 new 运算符：

```
#ifdef _DEBUG
#ifndef DBG_NEW
#define DBG_NEW new (_NORMAL_BLOCK, __FILE__, __LINE__)
#define new DBG_NEW
#endif
#endif // _DEBUG
```

请注意，这位于“#ifdef _DEBUG”语句中，因此仅在编译应用程序的调试版本时才会重新定义 new。这通常是你想要的。发布版本通常不执行任何内存泄漏检测。

你需要做的最后一件事是将以下行添加为 main() 函数中的第一行：

```
_CrtSetDbgFlag ( _CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF );
```

这告诉 Visual C++ CRT（C 运行时）库在应用程序退出时将所有检测到的内存泄漏写入调试输出控制台。对于前面的泄漏程序，调试控制台将包含类似于以下内容的行：

```
Detected memory leaks!
Dumping objects ->
c:\leaky\leaky.cpp(15) : {147} normal block at 0x014FA8F8, 4 bytes long.
Data: < > 00 00 00 00
c:\leaky\leaky.cpp(33) : {146} normal block at 0x014F5048, 4 bytes long.
Data: <^A> 50 61 20 01
Object dump complete.
```

输出清楚地显示了在哪个文件的哪一行分配了内存但从未释放。行号位于文件名后面的括号之间。花括号之间的数字是内存分配的计数器。例如，{147} 表示程序启动以来的第 147 次分配。你可以使用 VC++ _CrtSetBreakAlloc() 函数告诉 VC++ 调试运行时在某个分配时进入调试器。

