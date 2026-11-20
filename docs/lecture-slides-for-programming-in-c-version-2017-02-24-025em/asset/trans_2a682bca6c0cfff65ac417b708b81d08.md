

## ADL 示例

```
#include <iostream>
#include <string>

using namespace std::string_literals;

namespace N {
  struct C {};
  void f(int) {std::cout << "N::f\n";}
  void g(C x) {std::cout << "N::g\n";}
  void h(const std::string& x) {std::cout << "N::h\n";}
  namespace M {
    void f(int x) {std::cout << "N::M::f\n";}
    // hides N::f
    void g(int x) {std::cout << "N::M::g\n";}
    // hides N::g
    void h() {std::cout << "N::M::h\n";} // hides N::h
    void u() {
      N::C c;
      f(42); // calls N::M::f (ADL looks nowhere)
      g(c); // calls N::g via ADL (ADL looks in N)
      h("hi"s); // ERROR: lookup finds N::M::h
    // (ADL does not look in N)
    }
  }
}

int main() {N::M::u();}
```

- 考虑两个类类型 T 的对象 x 和 y，其值需要交换。
- 如果类 T 出于效率原因提供了自己的 swap 函数，通常希望使用它。
- 在没有此类函数的情况下，通常希望回退到使用 std::swap。
- 上述行为可以通过如下代码实现：

```
using std::swap;
swap(x, y);
```

- 如果类型 T 提供了自己的 swap 函数，swap 的名称查找将通过 ADL 得到此函数。
- 否则，名称查找将找到 std::swap。
- 因此，如上述代码将在可用时使用更高效的 swap 函数，并以 std::swap 函数作为回退。

## 第 3 部分

## 更多 C++

## 第 3.1 节

## 智能指针

## 第 3.1.1 节

## 简介

### 内存管理、所有权和原始指针

- 动态分配内存块的所有者有责任在不再需要时释放该内存
- 因此，管理动态分配的内存本质上归结为所有权管理问题
- 原始指针与其所指向的内存不存在任何所有权关系
- 因此，原始指针本身不直接参与内存管理（例如，释放）
- 原始指针在存在异常时往往会出问题，因为此类指针不知道如何释放其所指向的内存
- 原始指针仅应在不需要对被指向对象承担所有权责任的情况下使用（例如，仅观察对象而不管理其关联内存）

### 智能指针

- 智能指针是具有类似原始指针接口的对象（例如，提供间接/解引用和赋值等操作），但提供一些额外功能
- 智能指针为管理内存资源（即被指向的内存）提供 RAII 机制
- 与原始指针不同，智能指针拥有其所指向的内存
- 因此，智能指针必须提供在不再需要时释放所指向内存的机制
- 有些智能指针类型仅允许独占所有权，而其他类型允许共享所有权
- 智能指针的析构函数在不再需要时释放指针所指向的内存（即，不再有其他所有者）
- 智能指针在编写异常安全代码中起着关键作用
- 当需要跟踪一块内存的所有权时（例如，以便在不再需要时可以释放它），应始终使用智能指针（而不是原始指针）

## 第 3.1.2 节

## `std::unique_ptr` 类模板

- `std::unique_ptr` 是通过指针保留对象独占所有权的智能指针
- 声明：

```
template <class T, class Deleter = std::default_delete<T>>
class unique_ptr;
```

- T 是要管理的对象的类型（即被拥有的对象）
- Deleter 是用于删除被拥有对象的可调用实体
- 也通过部分特例化正确处理数组类型（例如，T 可以是 char 数组）
- 当 unique_ptr 对象超出作用域时，被拥有的对象被销毁
- 不能有两个 unique_ptr 对象拥有同一个对象
- unique_ptr 对象是可移动的；移动操作转移所有权
- unique_ptr 对象不可复制，因为复制会创建额外的所有者
- `std::make_unique` 模板函数常用于创建 unique_ptr 对象（出于异常安全原因）

### `std::unique_ptr` 模板类（续）

![](img/c86dde5803a22b036ed54d757bc4f205_521_0.png)

- 合理的实现在以下情况下对删除器状态的内存开销为零：
  - 默认删除器
  - 无状态的函子/闭包类型的删除器
- 如果删除器状态没有内存开销，`unique_ptr` 的内存开销与原始指针相同

### 构造、析构和赋值

| 成员名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造新的 `unique_ptr` |
| 析构函数 | 销毁被管理的对象（如果有） |
| operator= | 赋值 `unique_ptr` |

### 修改器

| 成员名称 | 描述 |
| :--- | :--- |
| release | 返回被管理对象的指针并释放所有权 |
| reset | 替换被管理的对象 |
| swap | 交换被管理的对象 |

### 观察器

| 成员名称 | 描述 |
| :--- | :--- |
| get | 返回被管理对象的指针 |
| get_deleter | 返回用于销毁被管理对象的删除器 |
| operator bool | 检查是否存在关联的被管理对象 |

### 解引用/下标访问

| 成员名称 | 描述 |
| --- | --- |
| `operator*` | 解引用指向被管理对象的指针 |
| `operator->` | 解引用指向被管理对象的指针 |
| `operator[]` | 提供对被管理数组的索引访问 |

```
#include <memory>
#include <cassert>

void func() {
    auto p1(std::make_unique<int>(42));
    assert(*p1 == 42);

    // std::unique_ptr<int> p3(p1); // ERROR: not copyable
    // p3 = p1; // ERROR: not copyable

    std::unique_ptr<int> p2(std::move(p1)); // OK: movable
    // Transfers ownership from p1 to p2, invalidating p1.
    assert(p1.get() == nullptr && *p2 == 42);

    p1 = std::move(p2); // OK: movable
    // Transfers ownership from p2 to p1, invalidating p2.
    assert(p2.get() == nullptr && *p1 == 42);

    p1.reset();
    // Invalidates p1.
    assert(p1.get() == nullptr);
}
```

## 第 3.1.3 节

## `std::shared_ptr` 类模板

- `std::shared_ptr` 是 *智能指针*，通过指针保留对象的 *共享* 所有权
- 声明：
  `template <class T> class shared_ptr;`
- T 是要管理的对象的类型（即被拥有的对象）
- 多个 `shared_ptr` 对象可以拥有同一个对象
- 当最后一个剩余的拥有 `shared_ptr` 对象被销毁、通过赋值被赋予另一个指针，或通过 `reset` 重置时，被拥有的对象被删除
- `shared_ptr` 对象是 *可移动的*，其中移动转移所有权
- `shared_ptr` 对象是 *可复制的*，其中复制创建额外的所有者
- `shared_ptr` 对象本身的线程安全性得到保证，但被拥有的对象不保证
- `std::make_shared`（和 `std::allocate_shared`）常用于创建 `shared_ptr` 对象（出于效率和异常安全原因）
- `shared_ptr` 的开销比 `unique_ptr` 大，因此除非需要共享所有权，否则应优先使用 `unique_ptr`

## `std::shared_ptr` 模板类（续）

![](img/c86dde5803a22b036ed54d757bc4f205_527_0.png)

- 每个 `shared_ptr<T>` 对象包含：
  - 类型 T 对象的指针（即被管理的对象或其子对象）
  - 指向控制块的指针
- 控制块包含：
  - 指向被管理对象的指针（用于删除）
  - 使用计数：指向对象的 `shared_ptr` 实例数量
  - 弱计数：稍后讨论
  - 其他数据（即删除器和分配器）
- 当使用计数达到零时，被管理的对象被删除

shared_ptr<T>
指向 T 对象的指针
指向控制块的指针

控制块
指向被管理对象的指针
使用计数 (1)
弱计数 (1)
其他数据

被管理对象
...
T 对象
...

shared_ptr<T>

指向 T 对象的指针
指向控制块的指针

shared_ptr<T>

指向 T 对象的指针
指向控制块的指针

控制块

指向被管理对象的指针
使用计数 (2)
弱计数 (1)
其他数据

被管理对象

:
T 对象
:

