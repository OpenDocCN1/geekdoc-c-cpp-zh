
C++11 提出的一些更改旨在解决所有这些问题。例如：

- 库组件不再允许假设特定类型的所有分配器都相等。
- 分配器特性解决了有状态分配器造成的一些问题。
- 作用域分配器适配器提供了将分配器从容器传播到所含元素的能力。

这些增强提供了构建多态分配器的工具，允许比较或分配两个具有不同分配器类型的容器，这些分配器类型派生自共同的分配器类型或容器使用的类型。但是，由于时间限制，标准多态分配器不是 C++11 的一部分⁴。

因此，类 scoped_allocator_adaptor 的目的是允许将分配器从容器传播到所含元素。但是，请注意，为了提供向后兼容性，C++11 默认仍然提供旧的分配器模型。在内部，一些分配器和分配器特性成员允许切换到新模型，类 scoped_allocator_adaptor<> 使用这些成员来为该功能提供便捷的接口。

要为容器及其元素一致地使用一个分配器，可以编写以下代码：

```
#include <scoped_allocator>
```

```
// use standard allocator and all elements:
```

```
std::list<int, std::scoped_allocator_adaptor<std::allocator<int>>> list1;
```

```
// use allocator MyAlloc<> for container and all elements:
```

```
std::list<int, std::scoped_allocator_adaptor<MyAlloc<int>>> list2;
```

您可以改用别名模板（参见第 3.1.9 节，第 27 页）。例如：

```
#include <scoped_allocator>
```

```
template <typename T, typename Alloc>
using MyList = std::list<T, std::scoped_allocator_adaptor<Alloc>>;
```

```
MyList<int, MyAlloc<int>> list2;
```

要为元素和容器使用不同的分配器，必须将元素分配器作为额外的模板参数传递。例如：

```
std::list<int, std::scoped_allocator_adaptor<MyAlloc1<int>, MyAlloc2<int>>> list;
```

同样，您可以传递更多的分配器类型来指定元素的元素的分配器，以此类推。

## S.3.2 C++98 的用户定义分配器

如第 19.2 节（第 1024 页）所述，通过提供以下内容，使用您自己的分配器非常简单：

- value_type 的类型定义，即传递的模板参数类型。
- 模板构造函数，在更改类型的同时复制内部状态。
- 成员 allocate()，用于提供新内存。
- 成员 deallocate()，用于释放不再需要的内存。
- 构造函数和析构函数（如有必要），用于初始化、复制和清理内部状态。
- 运算符 == 和 !=。

但是，在 C++11 之前，未为用户定义的分配器提供许多默认值。因此，您必须提供一些或多或少是平凡的额外成员。与第 19.2 节（第 1024 页）提供的分配器相对应，让我们来看一个满足 C++98 分配器要求的分配器。

```cpp
// alloc/myalloc0.hpp

#include <cstddef>
#include <memory>
#include <limits>

template <typename T>
class MyAlloc {
public:
    // type definitions
    typedef std::size_t     size_type;
    typedef std::ptrdiff_t  difference_type;
    typedef T*              pointer;
    typedef const T*        const_pointer;
    typedef T&              reference;
    typedef const T&        const_reference;
    typedef T               value_type;

    // constructors and destructor
    /* - nothing to do because the allocator has no state */
    MyAlloc() throw() {
    }

    MyAlloc(const MyAlloc&) throw() {
    }

    template <typename U>
    MyAlloc (const MyAlloc<U>&) throw() {
    }

    ~MyAlloc() throw() {
    }

    // allocate but don't initialize num elements of type T
    T* allocate (std::size_t num, const void* hint = 0) {
      // allocate memory with global new
      return static_cast<T*>(::operator new(num*sizeof(T)));
    }

    // deallocate storage p of deleted elements
    void deallocate (T* p, std::size_t num) {
      // deallocate memory with global delete
      ::operator delete(p);
    }

    // return address of values
    T* address (T& value) const {
      return &value;
    }
    const T* address (const T& value) const {
      return &value;
    }

    // return maximum number of elements that can be allocated
    std::size_t max_size () const throw () {
      // for numeric limits see Section 5.3, page 115
      return std::numeric_limits<std::size_t>::max() / sizeof(T);
    }

    // initialize elements of allocated storage p with value value
    void construct (T* p, const T& value) {
      // initialize memory with placement new
      ::new((void*)p)T(value);
    }

    // destroy elements of initialized storage p
    void destroy (T* p) {
      // destroy objects by calling their destructor
      p->~T();
    }

    // rebind allocator to type U
    template <typename U>
    struct rebind {
      typedef MyAlloc<U> other;
    };
};

// return that all specializations of this allocator are interchangeable
template <typename T1, typename T2>
bool operator==(const MyAlloc<T1>&,
                const MyAlloc<T2>&) throw() {
    return true;
}
template <typename T1, typename T2>
bool operator!=(const MyAlloc<T1>&,
                const MyAlloc<T2>&) throw() {
    return false;
}
```

如您所见，您还需要提供一些额外的类型、address() 成员、max_size()、construct()、destroy() 和 rebind 结构。这些成员的详细信息在第 S.3.4 节（第 1155 页）中描述。

## rebind<> 成员模板

分配器结构的一部分是一个名为 rebind<> 的成员模板。此模板结构允许任何分配器间接分配另一种类型的存储。例如，如果 Allocator 是分配器类型，则

```
Allocator::rebind<T2>::other
```

是同一分配器针对 T2 类型元素特化后的类型。

如果您实现一个容器，并且需要为与元素类型不同的类型分配内存，可以使用 rebind<>。例如，要实现一个 deque，通常需要内存来存放管理元素块的数组（有关 deque 的典型实现，参见第 7.4 节，第 283 页）。因此，您需要一个分配器来分配指向元素的指针数组：

```cpp
namespace std {
template <typename T,
          typename Allocator = allocator<T> >
class deque {
    ...
    private:
    // rebind allocator for type T*
    typedef typename allocator_traits<Allocator>::rebind_alloc
        PtrAllocator;
    Allocator alloc; // allocator for values of type T
    PtrAllocator block_alloc; // allocator for values of type T*
    T** elems; // array of blocks of elements
    ...
};
};
```

要管理 deque 的元素，必须有一个分配器来处理元素数组/块，另一个分配器来处理元素块数组。后者的类型为 PtrAllocator，它与元素使用的分配器相同。通过使用 rebind<>，元素的分配器（Allocator）绑定到元素数组的类型（T*）：

```
Before C++11, PtrAllocator would be defined as follows:
typedef typename Allocator:: template rebind<T*>::other
PtrAllocator;
```

## S.3.3 默认分配器

如果未传递特定分配器，则使用的默认分配器声明如下。⁵

```cpp
namespace std {
template <typename T>
class allocator {
public:
// type definitions
typedef size_t size_type;
typedef ptrdiff_t difference_type;
typedef T* pointer;
typedef const T* const_pointer;
typedef T& reference;
typedef const T& const_reference;
typedef T value_type;
// rebind allocator to type U
template <typename U>
struct rebind {
typedef allocator<U> other;
};
// return address of values
pointer address (reference value) const noexcept;
const_pointer address (const_reference value) const noexcept;
// constructors and destructor
allocator() noexcept;
allocator(const allocator&) noexcept;
```
