
仍然有一些地方，出于政治原因或缺乏合适的工具链，C 比 C++ 更受青睐。如果你必须使用 C，请使用 C 和 C++ 的公共子集编写。这样，你能获得一定的类型安全性，提高可移植性，并且当 C++ 特性可用时也能做好准备。另见 §1.3.3。

尽可能使用符合标准的实现，并尽量减少对语言中实现定义和未定义方面的依赖。设计时假定完整语言可用，仅在必要时使用变通方法。与针对 C++ 的最低公共子集进行设计相比，这会带来组织更好、更易维护的程序。

此外，仅在必要时使用特定于实现的语言扩展。另见 §1.3.2。

## 44.3 C/C++ 兼容性

除少数例外，C++ 是 C 的超集（这里指 C11，由 ISO/IEC 9899:2011(E) 定义）。

大多数差异源于 C++ 更强调类型检查。写得好的 C 程序往往也是 C++ 程序。编译器可以诊断 C++ 和 C 之间的每一处差异。

C99/C++11 的不兼容之处列在 §iso.C 中。撰写本文时，C11 仍然很新，大多数 C 代码是 Classic C 或 C99。

### 44.3.1 C 和 C++ 是兄弟

Classic C 有两个主要后代：ISO C 和 ISO C++。多年来，这些语言以不同的节奏、沿不同的方向演进。由此产生的一个结果是，每种语言都以略有不同的方式支持传统的 C 风格编程。由此产生的不兼容性会使同时使用 C 和 C++ 的人、用一种语言编写代码但使用另一种语言实现的库的人，以及为 C 和 C++ 实现库和工具的人生活痛苦。

我怎么能称 C 和 C++ 为兄弟呢？显然，C++ 是 C 的后代。不过，请看一个简化的家谱：

- 1967
- Simula
- BCPL
- B
- 1978
- K&R C
- Classic C
- 1980
- C with Classes
- 1985
- Early C++
- C89
- 1989
- ARM C++
- 1998
- C++98
- C99
- 2011
- C++11
- C11

实线表示大量特征的继承，虚线表示主要特征的借用，点线表示次要特征的借用。由此，ISO C 和 ISO C++ 成为 K&R C 的两个主要后代，并且互为兄弟。它们各自都带有 Classic C 的关键特征，并且没有哪一个与 Classic C 100% 兼容。我从一张曾贴在 Dennis Ritchie 终端上的贴纸中选取了“Classic C”这个术语。它是指 K&R C 加上枚举和结构体赋值。

不兼容性对程序员来说很麻烦，部分原因是它们会造成替代方案的组合爆炸。考虑一个简单的维恩图：

- C89
- C++98
- C99
- C++11
- C11

这些区域并非按比例绘制。C++11 和 C11 都以 K&R C 的大部分作为子集。C++11 以 C11 的大部分作为子集。有些特性属于大多数不同的区域。例如：

- 仅 C89：调用未声明的函数
- 仅 C99：变长数组（VLAs）
- 仅 C++：模板
- C89 和 C99：Algol 风格函数定义
- C89 和 C++：将 C99 关键字 `restrict` 用作标识符
- C++ 和 C99：`//` 注释
- C89、C++ 和 C99：`struct`s
- 仅 C++11：移动语义（使用右值引用；`&&`）
- 仅 C11：使用 `_Generic` 关键字的类型泛型表达式
- C++11 和 C11：原子操作

请注意，C 和 C++ 之间的差异不一定是 C++ 中对 C 所做修改的结果。在若干情况下，不兼容性源于这些特性在 C++ 中已很常见之后很久，才以不兼容的方式被采纳到 C 中。例如，将 `T*` 赋给 `void*` 的能力，以及全局 const 的链接 [Stroustrup,2002]。有时，某个特性甚至在其成为 ISO C++ 标准的一部分之后，才以不兼容的方式被采纳到 C 中，例如 `inline` 含义的细节。

### 44.3.2 “静默”差异

除少数例外，同时是 C++ 和 C 的程序在两种语言中具有相同的含义。幸运的是，这些例外（通常称为*静默差异*）相当晦涩：

- 在 C 中，字符常量和枚举的大小等于 `sizeof(int)`。在 C++ 中，`sizeof('a')` 等于 `sizeof(char)`。
- 在 C 中，枚举常量是 `int`，而 C++ 实现可以选择最适合枚举的大小（§8.4.2）。
- 在 C++ 中，`struct` 的名称会被引入到其声明所在的作用域中；在 C 中则不会。

因此，在内部作用域中声明的 C++ `struct` 名称可以隐藏外部作用域中的名称。例如：

```c
int x[99];

void f()
{
    struct x { int a; };
    sizeof(x);
    /* size of the array in C, size of the struct in C++ */
    sizeof(struct x); /* size of the struct */
}
```

### 44.3.3 不是 C++ 的 C 代码

造成大多数实际问题的 C/C++ 不兼容性并不微妙。大多数都很容易被编译器捕获。本节给出不是 C++ 的 C 代码示例。其中大多数在现代 C 中被视为糟糕的风格，甚至已过时。完整的不兼容性列表可在 §iso.C 中找到。

- 在 C 中，大多数函数可以在没有先前声明的情况下被调用。例如：

```c
int main() // not C++; poor style in C
{
    double sq2 = sqrt(2);
    /* call undeclared function */
    printf("the square root of 2 is %g\n",sq2);
    /* call undeclared function */
}
```

对于 C，通常建议完整、一致地使用函数声明（函数原型）。在遵循这一合理建议的地方，尤其是在 C 编译器提供选项来强制实施的地方，C 代码符合 C++ 规则。在调用未声明函数的地方，你必须相当了解这些函数以及 C 的规则，才能知道自己是犯了错误还是引入了可移植性问题。例如，前面的 main() 作为 C 程序至少包含两个错误。

- 在 C 中，声明时未指定任何参数类型的函数可以接受任意数量的任意类型参数。

```c
void f();
/* argument types not mentioned */
void g()
{
    f(2); /* poor style in C; not C++ */
}
```

这种用法在 ISO C 中被视为已过时。

- 在 C 中，可以使用一种语法定义函数，该语法在参数列表之后可选地指定参数类型：

  ```c
  void f(a,p,c) char *p; char c; { /* ... */ }
  /* C; not C++ */
  ```

  这样的定义必须重写：

  ```c
  void f(int a, char* p, char c) { /* ... */ }
  ```

- 在 C 中，结构体可以在返回类型和参数类型声明中定义。例如：

  ```c
  struct S { int x,y; } f();
  /* C; not C++ */

  void g(struct S { int x,y; } y);
  /* C; not C++ */
  ```

  C++ 的类型定义规则使这样的声明毫无用处，并且不允许使用。

在 C 中，整数可以赋给枚举类型的变量：

```c
enum Direction { up, down };
```

```c
enum Direction d = 1; /* error : int assigned to Direction; OK in C */
```

C++ 提供的关键字比 C 多得多。如果其中某个关键字在 C 程序中作为标识符出现，则必须修改该程序，使其成为 C++ 程序：

### 不是 C 关键字的 C++ 关键字

- alignas
- alignof
- and
- and_eq
- asm
- bitand
- bitor
- bool
- catch
- char16_t
- char32_t
- class
- compl
- const_cast
- constexpr
- decltype
- delete
- dynamic_cast
- explicit
- false
- friend
- inline
- mutable
- namespace
- new
- noexcept
- not
- not_eq
- nullptr
- operator
- or
- or_eq
- private
- protected
- public
- reinterpret_cast
- static_assert
- static_cast
- template
- this
- thread_local
- throw
- true
- try
- typedef
- typename
- using
- virtual
- wchar_t
- xor
- xor_eq

此外，单词 `export` 保留供将来使用。C99 采纳了 `inline`。

在 C 中，一些 C++ 关键字是标准头文件中定义的宏：

### 是 C 宏的 C++ 关键字

```c
and and_eq bitand bitor
bool compl
false not not_eq
or or_eq true
wchar_t
xor
xor_eq
```

这意味着在 C 中，可以使用 `#ifdef` 对它们进行测试、重新定义等。
