

## 表 19 — 面向独立实现的 C++ 头文件

| 小节 | 头文件 |
| :--- | :--- |
| 21.2 类型 | <ciso646> |
| 21.3 实现属性 | <cfloat> <limits> <climits> |
| 21.4 整数类型 | <cstdint> |
| 21.5 启动与终止 | <cstdlib> |
| 21.6 动态内存管理 | <new> |
| 21.7 类型识别 | <typeinfo> |
| 21.8 异常处理 | <exception> |
| 21.9 初始化列表 | <initializer_list> |
| 21.10 其他运行时支持 | <cstdarg> |
| 21.15 类型特征 | <type_traits> |
| 32 原子操作 | <atomic> |
| D.4.2, D.4.3 已弃用的头文件 | <cstdalign> <cstdbool> |

## 20.5.2 使用库

### 20.5.2.1 概述

本节描述 C++ 程序如何访问 C++ 标准库的设施。20.5.2 描述翻译阶段 4 期间的效果，而 20.5.2.3 描述阶段 8（5.2）期间的效果。

### 20.5.2.2 头文件

- 1. C++ 标准库中的实体定义在头文件中，当翻译单元包含适当的 #include 预处理指令（19.2）时，其内容即可供该翻译单元使用。

- 2. 翻译单元可以按任意顺序包含库头文件（第 5 章）。每个头文件可以包含多次，其效果与仅包含一次相同，但包含 <cassert> 或 <assert.h> 中的任意一个的效果每次都取决于词法上当前的 NDEBUG 定义。173

- 3. 翻译单元只能在任何声明或定义之外包含头文件，并且应在该翻译单元中对该头文件声明的任何实体的首次引用之前（词法上）包含该头文件。不要求诊断。

### 20.5.2.3 链接

- 1. C++ 标准库中的实体具有外部链接（6.5）。除非另有说明，对象和函数具有默认的 extern "C++" 链接（10.5）。

- 2. 来自 C 标准库并声明具有外部链接的名称是否具有 extern "C" 或 extern "C++" 链接由实现定义。建议实现为此目的使用 extern "C++" 链接。174

- 3. 库中定义且 C++ 程序所需的对象和函数在程序启动前包含在程序中。

- 4. 另请参见替换函数（20.5.4.6）、运行时更改（20.5.4.7）。

173) 这与 C 标准库相同。

174) 声明来自 C 标准库的对象或函数签名的唯一可靠方式是包含声明它的头文件，而不考虑 C 标准 7.1.4 节中授予的灵活性。

## 20.5.3 类型和表达式的要求 [utility.requirements]

20.5.3.1 描述用于实例化 C++ 标准库中定义的模板的类型和表达式的要求。20.5.3.2 描述可交换类型和可交换表达式的要求。20.5.3.3 描述支持空值的指针类似类型的要求。20.5.3.4 描述哈希函数对象的要求。20.5.3.5 描述存储分配器的要求。

### 20.5.3.1 模板实参要求 [utility.arg.requirements]

C++ 标准库中的模板定义引用了各种命名要求，其详细内容列于表 20–27 中。在这些表中，T 是由实例化模板的 C++ 程序提供的对象或引用类型；a、b 和 c 是类型（可能是 const）T 的值；s 和 t 是类型 T 的可修改左值；u 表示一个标识符；rv 是类型 T 的右值；v 是类型（可能是 const）T 的左值或类型 const T 的右值。

一般来说，不需要默认构造函数。某些容器类成员函数签名将 T() 指定为默认实参。如果使用默认实参（11.3.6）调用其中一个签名，则 T() 应为定义明确的表达式（11.6）。

| 表达式 | 返回类型 | 要求 |
| --- | --- | --- |
| a == b | 可转换为 bool | == 是等价关系，即具有以下属性：— 对于所有 a，a == a。— 如果 a == b，则 b == a。— 如果 a == b 且 b == c，则 a == c。 |

| 表达式 | 返回类型 | 要求 |
| --- | --- | --- |
| a < b | 可转换为 bool | < 是严格弱序关系（28.7） |

| 表达式 | 后条件 |
| --- | --- |
| T t; | 对象 t 被默认初始化 |
| T u(); | 对象 u 被值初始化或聚合初始化 |
| T() | 类型 T 的对象被值初始化或聚合初始化 |

### 20.5.3.2 可交换要求 [swappable.requirements]

本小节提供可交换类型和表达式的定义。在这些定义中，令 t 表示类型 T 的表达式，令 u 表示类型 U 的表达式。

## 表 23 — MoveConstructible 要求

| 表达式 | 后条件 |
| :--- | :--- |
| `T u = rv;` | u 等价于构造前 rv 的值 |
| `T(rv)` | T(rv) 等价于构造前 rv 的值 |
| rv 的状态未指定。[注：rv 仍必须满足正在使用的库组件的要求。无论 rv 是否已被移动，那些要求中列出的操作都必须按指定工作。— 注结束] | |

## 表 24 — CopyConstructible 要求（除 MoveConstructible 之外）

| 表达式 | 后条件 |
| :--- | :--- |
| `T u = v;` | v 的值保持不变且等价于 u |
| `T(v)` | v 的值保持不变且等价于 T(v) |

## 表 25 — MoveAssignable 要求

| 表达式 | 返回类型 | 返回值 | 后条件 |
| :--- | :--- | :--- | :--- |
| `t = rv` | T& | t | 如果 t 和 rv 不引用同一对象，t 等价于赋值前 rv 的值 |
| rv 的状态未指定。[注：无论 t 和 rv 是否引用同一对象，rv 仍必须满足正在使用的库组件的要求。无论 rv 是否已被移动，那些要求中列出的操作都必须按指定工作。— 注结束] | | | |

## 表 26 — CopyAssignable 要求（除 MoveAssignable 之外）

| 表达式 | 返回类型 | 返回值 | 后条件 |
| :--- | :--- | :--- | :--- |
| `t = v` | T& | t | t 等价于 v，v 的值保持不变 |

## 表 27 — Destructible 要求

| 表达式 | 后条件 |
| :--- | :--- |
| `u.~T()` | u 拥有的所有资源被回收，未传播任何异常。 |

- 2 当且仅当满足以下条件时，对象 t 与对象 u 可交换：
  - (2.1) — 在下文描述的上下文中求值时，表达式 swap(t, u) 和 swap(u, t) 有效，且
  - (2.2) — 这些表达式具有以下效果：
    - (2.2.1) — t 引用的对象具有 u 原本持有的值，且
    - (2.2.2) — u 引用的对象具有 t 原本持有的值。

对 swap(t, u) 和 swap(u, t) 求值的上下文应确保通过重载决议（16.3）在包含以下内容的候选集中选择名为“swap”的二元非成员函数：

- — <utility>（23.2）中定义的两个 swap 函数模板，以及
- — 实参相关查找（6.4.2）产生的查找集。

> [注：如果 T 和 U 都是基本类型或基本类型的数组，且头文件 <utility> 的声明在作用域中，则上述整体查找集等同于对表达式 std::swap(t, u) 或 std::swap(u, t)（视情况而定）应用限定名查找。— 注结束]

> [注：未指定具有可交换要求的库组件是否包含头文件 <utility> 以确保适当的求值上下文。— 注结束]

右值或左值 t 当且仅当 t 分别与类型 T 的任何右值或左值可交换时，才可交换。

满足任何迭代器要求（27.2）的类型 X 如果对于类型 X 的任何可解引用对象 x，*x 可交换，则满足 ValueSwappable 的要求。

[示例：用户代码可以在各种条件下确保 swap 调用的求值在适当的上下文中进行，如下所示：

```
#include <utility>
// Requires: std::forward<T>(t) shall be swappable with std::forward<U>(u).
template <class T, class U>
void value_swap(T& t, U& u) {
using std::swap;
swap(std::forward<T>(t), std::forward<U>(u)); // OK: uses "swappable with" conditions
} // for rvalues and lvalues
```

```
// Requires: lvalues of T shall be swappable.
template <class T>
void lv_swap(T& t1, T& t2) {
using std::swap;
swap(t1, t2); // OK: uses swappable conditions for
} // lvalues of type T
```

```
namespace N {
struct A { int m; };
struct Proxy { A* a; };
Proxy proxy(A& a) { return Proxy{ a }; }
void swap(A& x, Proxy p) {
std::swap(x.m, p.a->m); // OK: uses context equivalent to swappable
} // conditions for fundamental types
void swap(Proxy p, A& x) { swap(x, p); } // satisfy symmetry constraint
}
```

```
int main() {
int i = 1, j = 2;
lv_swap(i, j);
assert(i == 2 && j == 1);
}
N::A a1 = { 5 }, a2 = { -5 };
value_swap(a1, proxy(a2));
```

