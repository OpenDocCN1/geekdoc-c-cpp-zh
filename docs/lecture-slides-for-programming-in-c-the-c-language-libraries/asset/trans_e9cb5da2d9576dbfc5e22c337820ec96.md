

```cpp
#include <new>
#include <vector>
#include <cassert>
#include <utility>

void func_1() {
    int buffer;
    int* ip = new (static_cast<void*>(&buffer)) int(42);
    assert(ip == &buffer && buffer == 42);
}

void func_2() {
    alignas(int) char buffer[sizeof(int)];
    int* ip = new (static_cast<void*>(buffer)) int(42);
    assert(static_cast<void*>(ip) == buffer && *ip == 42);
}

template <class T, class... Args>
T* construct_at(void* ptr, Args&&... args) {
    return ::new (ptr) T(std::forward<Args>(args)...);
}

void func_3() {
    alignas(std::vector<int>) char buffer[sizeof(std::vector<int>)];
    std::vector<int>* vp = construct_at<std::vector<int>>(buffer, 1000, 42);
    assert(static_cast<void*>(vp) == buffer && vp->size() == 1000 &&
           (*vp)[0] == 42);
    // ... (destroy vector)
}
```

## 直接调用析构函数

- 可以直接调用类对象的析构函数
- 只有在非常特殊的情况下才需要直接调用析构函数
- 用于必须将内存释放与对象销毁分开执行的场景（在这种情况下，不能使用 delete 表达式，因为它会同时执行销毁和释放）
- 典型用例是实现容器类，其中容器中存储对象的销毁与该对象所占内存的释放在不同时间点进行
- 给定指向类型 T 类对象的指针 p，可以通过指针使用以下语法直接调用析构函数：

```
p->~T()
```

- 示例：

```
alignas(std::vector<int>) char buf[
    sizeof(std::vector<int>)];
std::vector<int>* vp = new (static_cast<void*>(buf))
    std::vector<int>(1024);
vp->~vector();
```

## 第 3.1.2 节

## 关于内存管理的更多内容

- 出于内存管理目的，通常需要获取对象的地址
- 如果类重载了取地址运算符，获取对象地址会变得更加困难
- 为方便起见，标准库提供 `std::addressof` 函数模板用于查询对象地址，即使类重载了取地址运算符，它也能返回正确结果
- 声明：

```
template <class T>
constexpr T* addressof(T& arg) noexcept;

template <class T>
const T* addressof(const T&&) = delete;
```

- 任何时候，只要需要获取可能重载了取地址运算符的类的对象地址，都应该使用 addressof 函数
- 示例：

```
template <class T> foo(const T& x) {
const T* p = std::addressof(x);
// ...
}
```

```cpp
#include <iostream>
#include <cassert>
#include <memory>

// class that overloads address-of operator
class Foo {
public:
    Foo(int i) : i_(i) {}
    const Foo* operator&() const {return nullptr;}
    Foo* operator&() {return nullptr;}
    int get() const {return i_;}
    // ...
private:
    int i_;
};

int main() {
    Foo f(42);
    assert(&f == nullptr);
    assert(std::addressof(f) != nullptr &&
    std::addressof(f)->get() == 42);
    std::cout << std::addressof(f) << '\n';
}
```

- 经常需要特定大小和对齐方式的缓冲区
- 为方便起见，标准库提供 `std::aligned_storage` 类模板用于指定此类缓冲区
- 声明：

```
template <std::size_t Size, std::size_t Align = __default_alignment> struct aligned_storage;
```

- Size 是存储缓冲区的大小（以字节为单位）
- Align 是存储缓冲区的对齐方式（其默认值取决于实现）
- 为进一步方便，还提供了 `std::aligned_storage_t` 别名模板
- 声明：

```
template <std::size_t Size, std::size_t Align = __default_alignment> using aligned_storage_t = typename aligned_storage<Size, Align>::type;
```

- 示例：

```
std::aligned_storage_t<sizeof(std::string), alignof(std::string)> buffer;
```

## 可选值示例

- 考虑一个名为 `optval` 的容器类，它可以持有可选值
- 该类以可选值的类型 `T` 为模板参数
- 容器对象处于以下两种状态之一：
    - 持有类型 `T` 的值
    - 不持有任何值
- 可以查询容器是否持有值，如果是，则可以访问持有的值
- 与 `std::optional` 在精神上有些相似
- 想要将类型 `T` 的对象存储在 *optval 对象本身中*
- 不需要内存分配
- 示例演示了使用定位 new（在内存特定位置构造对象）和直接调用析构函数

```cpp
#include <new>
#include <type_traits>

template <class T> class optval {
public:
    optval() : valid_(false) {}
    ~optval() { clear(); }
    optval(const optval&) = delete; // for simplicity
    optval& operator=(const optval&) = delete; // for simplicity
    bool has_value() const noexcept { return valid_; }
    const T& get() const { return reinterpret_cast<const T&>(storage_); }
    void clear() noexcept {
        if (valid_) {
            reinterpret_cast<T*>(&storage_)->~T();
            valid_ = false;
        }
    }
    void set(const T& value) {
        clear();
        ::new (static_cast<void*>(&storage_)) T(value);
        valid_ = true;
    }
private:
    bool valid_; // is value valid?
    std::aligned_storage_t<sizeof(T), alignof(T)> storage_;
    // storage for value
    // or alternatively: alignas(T) char storage_[sizeof(T)];
};
```

```cpp
#include <cassert>
#include <string>
#include <iostream>
#include "optional_l_util.hpp"

int main() {
    optval<std::string> s;
    assert(!s.has_value());
    s.set("Hello, World");
    assert(s.has_value());
    std::cout << s.get() << '\n';
    s.clear();
    assert(!s.has_value());
}
```

## 处理未初始化存储

- 有时可能需要处理未初始化的存储
- 可能希望在未初始化存储中构造对象（通过使用定位 new 调用构造函数），并稍后销毁对象
- 可能希望将对象移动或复制到未初始化存储中（通过使用定位 new 调用移动或复制构造函数）
- 执行上述操作所需的代码并不很长，但必须小心编写，以确保正确处理异常
- 标准库提供执行这些操作的函数以方便使用
- 这些函数对于不使用符合标准的分配器来管理内存的代码很有用

## 对未初始化内存的操作

| 名称 | 描述 |
| --- | --- |
| `uninitialized_copy` | 将对象范围复制到未初始化的内存区域 |
| `uninitialized_copy_n` | 将指定数量的对象复制到未初始化的内存区域 |
| `uninitialized_fill` | 将对象复制到由范围定义的未初始化内存区域 |
| `uninitialized_fill_n` | 将对象复制到由起始位置和计数定义的未初始化内存区域 |
| `uninitialized_move` | 将对象范围移动到未初始化的内存区域 |
| `uninitialized_move_n` | 将指定数量的对象移动到未初始化的内存区域 |
| `uninitialized_default_construct` | 在由范围定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_default_construct_n` | 在由起始位置和计数定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_value_construct` | 在由范围定义的未初始化内存区域中通过值初始化构造对象 |
| `uninitialized_value_construct_n` | 在由起始位置和计数定义的未初始化内存区域中通过值初始化构造对象 |
| `destroy_at` | 销毁给定地址处的对象 |
| `destroy` | 销毁对象范围 |
| `destroy_n` | 销毁范围中指定数量的对象 |

```cpp
template<class InputIter, class ForwardIter>
ForwardIter uninitialized_copy(InputIter first, InputIter last,
                               ForwardIter result) {
    using Value = typename std::iterator_traits<ForwardIter>::value_type;
    ForwardIter current = result;
    try {
        for (; first != last; ++first, (void) ++current) {
            ::new (static_cast<void*>(std::addressof(*current))) Value(*first);
        }
    } catch (...) {
        for (; result != current; ++result) {
            result->~Value();
        }
        throw;
    }
    return current;
}
```

```cpp
template <class ForwardIter>
void destroy(ForwardIter first, ForwardIter last) {
    for (; first != last; ++first) {
        std::destroy_at(std::addressof(*first));
    }
}
```

```cpp
template <class T>
void destroy_at(T* p) { p->~T(); }
```

