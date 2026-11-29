

```cpp
#include <opencl_memory>

kernel void foo([[cl::max_size(65536)]] cl::constant_ptr<int> arg) {
  //...
}
```

## 2.8.5. 可选循环属性

### cl::unroll_hint

`[[cl::unroll_hint(n)]]` 属性限定符可用于指定循环（`for`、`while` 和 `do` 循环）可以被展开。该属性限定符可用于指定完全展开或按指定数量进行部分展开。这是一个编译器提示，编译器可以忽略此指令。

`n` 是循环展开因子，必须是正整数编译时常量表达式。展开因子为 1 会禁用展开。如果未指定 `n`，编译器将确定该循环的展开因子。

> `[[cl::unroll_hint(n)]]` 属性限定符必须紧接在要受影响的循环之前出现。

示例：

```cpp
[[cl::unroll_hint(2)]]
while (*s != 0)
    *p++ = *s++;
```

这告诉编译器将上述 while 循环展开 2 倍。

```cpp
[[cl::unroll_hint]]
for (int i=0; i<2; i++) {
    //...
}
```

在上面的示例中，编译器将确定循环展开多少。

```cpp
[[cl::unroll_hint(1)]]
for (int i=0; i<32; i++) {
    //...
}
```

上面是一个不应展开循环的示例。

以下是一些无效使用 `[[cl::unroll_hint(n)]]` 的示例。

```cpp
[[cl::unroll_hint(-1)]]
while (/* ... */) {
  //...
}
```

上面的示例是循环展开因子的无效用法，因为循环展开因子为负数。

```cpp
[[cl::unroll_hint]]
if(/* ... */) {
  //...
}
```

上面的示例无效，因为 unroll_hint 属性限定符被用于非循环构造。

```cpp
kernel void my_kernel(/* ... */)
{
  int x;
  [[cl::unroll_hint(x)]]
  for (int i=0; i<x; i++)
  {
    //...
  }
}
```

上面的示例无效，因为循环展开因子不是编译时常量表达式。

### cl::ivdep

`[[cl::ivdep]]`（忽略向量依赖）属性限定符是给编译器的提示，可以出现在循环中，用于指示编译器可以假设循环迭代之间没有内存依赖，以便自动向量化循环的连续迭代。该属性限定符可以采用以下形式之一：

```cpp
[[cl::ivdep]]
[[cl::ivdep(len)]]
```

如果指定了参数 len，则用于指定没有循环携带依赖的最大连续迭代次数。len 是任何循环携带依赖距离的下界，并且适用于任意对齐。例如，任意 4 个连续迭代都可以使用 cl::ivdep(4) 进行向量化。len 参数必须是正整数。是否自动向量化完整循环的最终决定可能还取决于其他编译器启发式方法以及标志，例如 -cl-fast-relaxed-math 以忽略非结合操作。

示例：

```cpp
[[cl::ivdep]]
for (int i=0; i<N; i++) {
    C[i+offset] = A[i+offset] * B[i+offset];
}
```

在上面的示例中，假设 A 和 B 不是受限指针，则无法知道 C 是否与 A 或 B 别名。将 [[cl::ivdep]] 属性放在循环之前，可让编译器假设循环迭代之间没有内存依赖。

```cpp
[[cl::ivdep(8)]]
for (int i=0; i<N; i++) {
    A[i+K] = A[i] * B[i];
}
```

在上面的示例中，缓冲区 A 在循环迭代中被读取和写入。在每次迭代中，对 A 的读取和写入针对不同的索引。在这种情况下，将循环向量化为大于 K 的向量长度是不安全的，因此 len 参数被指定为一个已知不大于 K 在循环执行期间可能取到的任何值的值。在此示例中，我们由 len 保证 K 将始终大于或等于 8。

以下是一个无效使用 [[cl::ivdep]] 的示例。

```cpp
[[cl::ivdep(-1)]]
for (int i=0; i<N; i++) {
    C[i+offset] = A[i+offset] * B[i+offset];
}
```

上面的示例是属性限定符的无效用法，因为 len 为负数。

## 2.8.6. 扩展属性限定符

属性语法可以针对标准语言扩展和供应商特定扩展进行扩展。任何扩展都应遵循 OpenCL 2.2 扩展规范第 9 节引言中概述的命名约定。

属性旨在为编译器提供有用的提示。我们的意图是，特定的 OpenCL 实现可以自由地忽略所有属性，并且生成的可执行二进制文件将产生相同的结果。这并不排除实现利用属性提供的附加信息，并按照其认为合适的方式执行优化或其他转换。在这种情况下，程序员有责任保证所提供的信息在某种意义上正确。

## 2.9. 限制

OpenCL C++ 不支持以下 C++14 特性：

- `dynamic_cast` 运算符（*ISO C++ 第 5.2.7 节*）
- 类型识别（*ISO C++ 第 5.2.8 节*）
- 递归函数调用（*ISO C++ 第 5.2.2 节，第 9 项*），除非它们是编译时常量表达式
- 非定位 `new` 和 `delete` 运算符（*ISO C++ 第 5.3.4 和 5.3.5 节*）
- `register` 和 `thread_local` 存储限定符（*ISO C++ 第 7.1.1 节*）
- 虚函数限定符（*ISO C++ 第 7.1.2 节*）
- 函数指针（*ISO C++ 第 8.3.5 和 8.5.3 节*），除非它们是编译时常量表达式
- 虚函数和抽象类（*ISO C++ 第 10.3 和 10.4 节*）
- 异常处理（*ISO C++ 第 15 节*）
- C++ 标准库（*ISO C++ 第 17 ... 30 节*）
- 无隐式 lambda 到函数指针转换（*ISO C++ 第 5.1.2 节，第 6 项*）
- 可变参数函数（*ISO C99 第 7.15 节，可变参数 `<stdarg.h>`*）
- 并且，与 C++ 一样，OpenCL C++ 不支持变长数组（*ISO C99，第 6.7.5 节*）
- 不可约控制流是否合法由实现定义。

为避免与上述内容产生潜在混淆，请注意以下特性*确实*受 OpenCL C++ 支持：

- 支持所有可变参数模板（*ISO C++ 第 14.5.3 节*），包括可变参数函数模板。
- 支持虚继承（*ISO C++ 第 10.1 节，第 4 项*）。

本页引用 *ISO C99* 而不是 *ISO C11*，因为 *ISO C++14* 文档在 *ISO C++ 第 1.2 节和附录 C* 中引用了 *ISO C99*。

## 第 3 章 OpenCL C++ 标准库

OpenCL C++ 不支持 C++14 标准库，而是实现其自己的标准库。不会自动包含任何 OpenCL 类型和函数。

### 3.1. OpenCL 定义

头文件 `<opencldef>` 定义 OpenCL 标量、向量类型和宏。保证 `cl_*` 类型的大小与 cl_platform.h 文件中定义的其主机对应类型完全相同。

### 3.1.1. 头文件 `<opencldef>` 概要

```cpp
#define __OPENCL_CPP_VERSION__ 100

typedef __SIZE_TYPE__      size_t;
typedef __PTRDIFF_TYPE__   ptrdiff_t;
typedef decltype(nullptr)  nullptr_t;
#define NULL               nullptr

typedef __INT8_TYPE__      int8_t    [[cl::aligned(1)]];
typedef __UINT8_TYPE__     uint8_t   [[cl::aligned(1)]];
typedef __INT16_TYPE__     int16_t   [[cl::aligned(2)]];
typedef __UINT16_TYPE__    uint16_t  [[cl::aligned(2)]];
typedef __INT32_TYPE__     int32_t   [[cl::aligned(4)]];
typedef __UINT32_TYPE__    uint32_t  [[cl::aligned(4)]];
typedef __INT64_TYPE__     int64_t   [[cl::aligned(8)]];
typedef __UINT64_TYPE__    uint64_t  [[cl::aligned(8)]];

#if   __INTPTR_WIDTH__ == 32
typedef int32_t            intptr_t;
typedef uint32_t           uintptr_t;
#elif __INTPTR_WIDTH__ == 64
typedef int64_t            intptr_t;
typedef uint64_t           uintptr_t;
#endif

namespace cl
{
using ::intptr_t;
using ::uintptr_t;
using ::ptrdiff_t;
using ::nullptr_t;
using ::size_t;
}

typedef int8_t             cl_char;
typedef uint8_t            cl_uchar;
typedef int16_t            cl_short;
typedef uint16_t           cl_ushort;
```

