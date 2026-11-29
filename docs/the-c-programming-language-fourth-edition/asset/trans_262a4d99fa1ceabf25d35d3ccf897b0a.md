
## 第 6 章 类型与声明

```
// pointer to character
using PF = int(*)(double); // pointer to function taking a double and returning an int
```

相似的类型可以将同一个名字定义为成员别名：

```
template<class T>
class vector {
using value_type = T;
// every container has a value_type
// ...
};

template<class T>
class list {
using value_type = T;
// every container has a value_type
// ...
};
```

无论好坏，类型别名都是其他类型的同义词，而不是不同的类型。也就是说，别名引用的是它所别名的那个类型。例如：

```
char* p1 = nullptr; // p1 is a char*
char* p3 = p1; // fine
```

希望拥有语义相同或表示相同但彼此不同的类型的人，应该看看枚举（§8.4）和类（第 16 章）。

一种较旧的语法使用关键字 typedef，并将被声明的名字放在变量声明中该名字原本会出现的位置；在许多上下文中，它可以等价地使用。例如：

```
typedef int int32_t; // equivalent to “using int32_t = int;”
typedef short int16_t; // equivalent to “using int16_t = short;”
typedef void(*PtoF)(int); // equivalent to “using PtoF = void(*)(int);”
```

当我们希望代码与底层机器的细节隔离时，会使用别名。名字 int32_t 表明我们希望它表示一个 32 位整数。如果我们用 int32_t 而不是“普通 int”来编写代码，那么就可以将代码移植到 sizeof(int)==2 的机器上，只需重新定义代码中唯一出现的 int32_t，使其使用更长的整数：using int32_t = long;

_t 后缀是别名（“typedef”）的惯例。int16_t、int32_t 以及其他此类别名可以在 <stdint>（§43.7）中找到。注意，按照类型的表示而不是用途来命名类型，未必是个好主意（§6.3.3）。

using 关键字也可以用来引入模板别名（§23.6）。例如：

```
template<typename T>
using Vector = std::vector<T, My_allocator<T>>;
```

我们不能将类型说明符（例如 unsigned）应用于别名。例如：

```
using Char = char;
using Uchar = unsigned Char; // error
using Uchar = unsigned char; // OK
```

### 6.6 建议

- [1] 有关语言定义问题的最终结论，请参见 ISO C++ 标准；§6.1。
- [2] 避免未指定行为和未定义行为；§6.1。
- [3] 隔离必须依赖实现定义行为的代码；§6.1。
- [4] 避免对字符的数值做出不必要的假设；§6.2.3.2，§10.5.2.1。
- [5] 记住以 0 开头的整数是八进制；§6.2.4.1。
- [6] 避免“魔法常量”；§6.2.4.1。
- [7] 避免对整数的大小做出不必要的假设；§6.2.8。
- [8] 避免对浮点类型的范围和精度做出不必要的假设；§6.2.8。
- [9] 优先使用 plain char，而不是 signed char 和 unsigned char；§6.2.3.1。
- [10] 注意有符号类型与无符号类型之间的转换；§6.2.3.1。
- [11] 每条声明只声明一个名字（仅一个）；§6.3.2。
- [12] 常见名字和局部名字保持简短，不常见名字和非局部名字保持较长；§6.3.3。
- [13] 避免看起来相似的名字；§6.3.3。
- [14] 为对象命名应反映其含义而不是其类型；§6.3.3。
- [15] 保持一致的命名风格；§6.3.3。
- [16] 避免全大写（ALL_CAPS）名字；§6.3.3。
- [17] 保持作用域小；§6.3.4。
- [18] 不要在同一作用域和外围作用域中使用相同的名字；§6.3.4。
- [19] 对于具有具名类型的声明，优先使用 {} 初始化语法；§6.3.5。
- [20] 对于使用 auto 的声明中的初始化，优先使用 = 语法；§6.3.5。
- [21] 避免未初始化变量；§6.3.5.1。
- [22] 在用于表示值的内置类型可能改变的情况下，使用别名为内置类型定义有意义的名字；§6.5。
- [23] 使用别名为类型定义同义词；使用枚举和类定义新类型；§6.5。

本页有意留空

## 指针、数组与引用

> 崇高与荒谬
> 往往如此密切相关，
> 以至于难以将它们分开归类。
> - 托马斯·潘恩

- 引言
  - void*；nullptr
- 指针
- 数组
  - 数组初始化器；字符串字面量
- 指向数组的指针
  - 遍历数组；多维数组；传递数组
- 指针与 const
- 指针与所有权
- 引用
  - 左值引用；右值引用；引用的引用；指针与引用
- 建议

### 7.1 引言

本章讨论用于引用内存的基本语言机制。显然，我们可以通过名字引用对象，但在 C++ 中，（大多数）对象“具有身份”。也就是说，它们驻留在内存中的特定地址，只要你知道对象的地址和类型，就可以访问该对象。用于保存和使用地址的语言构造是指针和引用。

### 7.2 指针

对于类型 T，T* 是“指向 T 的指针”类型。也就是说，类型为 T* 的变量可以保存类型为 T 的对象的地址。例如：

```
char c = 'a';
char* p = &c; // p holds the address of c; & is the address-of operator
```

或用图形表示：

- p:
- &c
- c: 'a'

对指针的基本操作是解引用，即引用指针所指向的对象。该操作也称为间接引用。解引用运算符是（前缀）一元 *。例如：

```
char c = 'a';
char* p = &c; // p holds the address of c; & is the address-of operator
char c2 = *p; // c2 == 'a'; * is the dereference operator
```

p 指向的对象是 c，而 c 中存储的值是 'a'，因此赋给 c2 的 *p 的值是 'a'。

可以对指向数组元素的指针执行一些算术运算（§7.4）。

指针的实现旨在直接映射到程序运行所在机器的寻址机制。大多数机器可以按字节寻址。不能按字节寻址的机器通常具有从字中提取字节的硬件。另一方面，很少有机器能直接寻址单个位。因此，能够独立分配并使用内置指针类型指向的最小对象是 char。注意，bool 占用的空间至少与 char 一样多（§6.2.8）。为了更紧凑地存储更小的值，你可以使用按位逻辑运算（§11.1.1）、结构中的位字段（§8.2.7）或 bitset（§34.2.2）。

* 表示“指向”，用作类型名的后缀。遗憾的是，指向数组的指针和指向函数的指针需要更复杂的表示法：

```
int* pi; // pointer to int
char** ppc; // pointer to pointer to char
int* ap[15]; // array of 15 pointers to ints
int (*fp)(char*); // pointer to function taking a char* argument; returns an int
int *f(char*); // function taking a char* argument; returns a pointer to int
```

声明语法的解释见 §6.3.1，完整语法见 §iso.A。

指向函数的指针可能很有用；它们在 §12.5 中讨论。指向类成员的指针在 §20.6 中介绍。

#### 7.2.1 void*

在低级代码中，我们偶尔需要存储或传递某个内存位置的地址，而实际上并不知道那里存储的是什么类型的对象。这时会使用 void*。你可以把 void* 读作“指向未知类型对象的指针”。

指向任何类型对象的指针都可以赋给 void* 类型的变量，但指向函数的指针（§12.5）或指向成员的指针（§20.6）不能。此外，void* 可以赋给另一个 void*，void* 可以比较相等和不等，并且 void* 可以显式转换为另一种类型。其他操作会不安全，因为编译器无法知道实际指向的是哪种对象。因此，其他操作会导致编译时错误。要使用 void*，我们必须显式地将其转换为指向特定类型的指针。例如：

```
void f(int* pi)
{
void* pv = pi; // ok: implicit conversion of int* to void*
*pv; // error: can’t dereference void*
++pv; // error: can’t increment void* (the size of the object pointed to is unknown)
int* pi2 = static_cast<int*>(pv); // explicit conversion back to int*
double* pd1 = pv; // error
double* pd2 = pi; // error
}
```
