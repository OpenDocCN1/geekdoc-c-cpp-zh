

## 操作

### allocator::allocator()

- 默认构造函数。
- 创建一个分配器对象。
- 自 C++11 起不再要求（但是，至少必须存在一个非拷贝/非转换构造函数）。

### allocator::allocator(const allocator& a)

- 拷贝构造函数。
- 拷贝一个分配器对象，以便从原始对象和副本分配的存储可以通过另一个对象释放。

### allocator::allocator(allocator&& a)

- 移动构造函数。
- 如果未提供，则使用拷贝构造函数。
- 移动一个分配器对象，以便从 a 分配的存储可以通过 *this 释放。
- 自 C++11 起提供。

### allocator::~allocator()

- 析构函数。
- 销毁一个分配器对象。

### pointer allocator::address(reference value)
### const_pointer allocator::address(const_reference value)

- 第一个形式返回指向非常量值的非常量指针。
- 第二个形式返回指向常量值的常量指针。
- 自 C++11 起不再要求。

### size_type allocator::max_size()

- 返回可以有意义地传递给 allocate() 以分配存储的最大值。
- 默认：`std::numeric_limits<allocator::size_type>::max()`。

### pointer allocator::allocate(size_type num)
### pointer allocator::allocate(size_type num, allocator<void>::const_pointer hint)

- 两种形式都返回类型 T 的 num 个元素的存储。
- 元素未被构造/初始化（未调用构造函数）。
- 可选的第二个参数具有特定于实现的含义。例如，实现可以使用它来帮助提高性能。
- 如果 num 等于 0，返回值未指定。

### void allocator::deallocate(pointer p, size_type num)

- 释放 p 引用的存储。
- p 的存储必须由相同或相等的分配器的 allocate() 分配。
- 元素必须已经被销毁。

### void allocator::construct(U* p, Args&&... args)

- 用 args 初始化 p 引用的一个元素的存储。
- 默认：`::new((void*)p) U(std::forward<Args>(args)...)`。
- 在 C++11 之前，第二个参数是 const T&。

### void allocator::destroy(U* p)

- 销毁 p 引用的对象而不释放存储。
- 为对象调用析构函数。
- 默认：`p->~U()`。

### bool operator==(const allocator& a1, const allocator& a2)

- 如果分配器 a1 和 a2 可互换，则返回 true。
- 如果从每个分配器分配的存储可以通过另一个释放，则两个分配器可互换。
- 在 C++11 之前，为了可被标准容器使用，同一类型的分配器被要求可互换，因此此函数始终必须返回 true。

### bool operator!=(const allocator& a1, const allocator& a2)

- 如果两个分配器不可互换，则返回 true。
- 它等价于 !(a1 == a2)。
- 在 C++11 之前，为了可被标准容器使用，同一类型的分配器被要求可互换，因此此函数始终必须返回 false。

### allocator select_on_container_copy_construction()

- 返回在容器拷贝构造时用于拷贝分配器的分配器。
- 默认：返回 `*this`。
- 自 C++11 起提供。

## S.3.5 未初始化内存实用工具详解

本节详细描述了未初始化内存的辅助函数。这些函数的示例异常安全实现基于 Greg Colvin 的代码，经许可使用。

```
void uninitialized_fill(ForwardIterator beg, ForwardIterator end, const T& value)
```

- 用 value 初始化范围 [beg, end) 中的元素。
- 此函数要么成功，要么没有效果。
- 此函数通常按如下方式实现：

```
namespace std {
template <typename ForwIter, typename T>
void uninitialized_fill(ForwIter beg, ForwIter end,
                        const T& value)
{
    typedef typename iterator_traits<ForwIter>::value_type VT;
    ForwIter save(beg);
    try {
        for (; beg != end; ++beg) {
            ::new (static_cast<void*>(&*beg)) VT(value);
        }
    }
    catch (...) {
        for (; save != beg; ++save) {
            save->~VT();
        }
        throw;
    }
}
}
```

```
ForwardIterator uninitialized_fill_n(ForwardIterator beg, Size num, const T& value)
```

- 从 beg 开始用 value 初始化 num 个元素。
- 返回最后一个初始化元素之后的位置。
- 此函数要么成功，要么没有效果。
- 此函数通常按如下方式实现：

```
namespace std {
template <typename ForwIter, typename Size, typename T>
ForwIter uninitialized_fill_n(ForwIter beg, Size num,
                              const T& value)
{
    typedef typename iterator_traits<ForwIter>::value_type VT;
    ForwIter save(beg);
    try {
        for (; num--; ++beg) {
            ::new (static_cast<void*>(&*beg)) VT(value);
        }
        return beg;
    }
    catch (...) {
        for (; save != beg; ++save) {
            save->~VT();
        }
        throw;
    }
}
}
```

- 有关 `uninitialized_fill_n()` 用法的示例，请参见第 19.3 节，第 1028 页。
- 在 C++11 之前，返回类型为 void。

```
ForwardIterator uninitialized_copy(InputIterator sourceBeg,
                                   InputIterator sourceEnd,
                                   ForwardIterator destBeg)
```

- 用范围 `[sourceBeg, sourceEnd)` 中的元素初始化从 `destBeg` 开始的内存。
- 返回最后一个初始化元素之后的位置。
- 此函数要么成功，要么没有效果。
- 此函数通常按如下方式实现：

```
namespace std {
template <typename InputIter, typename ForwIter>
ForwIter uninitialized_copy(InputIter pos, InputIter end,
                            ForwIter dest)
{
    typedef typename iterator_traits<ForwIter>::value_type VT;
    ForwIter save(dest);
    try {
        for (; pos != end; ++pos, ++dest) {
            ::new (static_cast<void*>(&*dest)) VT(*pos);
        }
        return dest;
    }
    catch (...) {
        for (; save != dest; ++save) {
            save->~VT();
        }
        throw;
    }
}
}
```

- 有关 `uninitialized_copy()` 用法的示例，请参见第 19.3 节，第 1028 页。

```
ForwardIterator uninitialized_copy_n(InputIterator sourceBeg,
                                     Size num,
                                     ForwardIterator destBeg)
```

- 用从 sourceBeg 开始的元素初始化从 destBeg 开始的内存中的 num 个元素。
- 返回最后一个初始化元素之后的位置。
- 此函数要么成功，要么没有效果。
- 此函数通常按如下方式实现：

```
namespace std {
    template <typename ForwIter, typename Size, typename ForwIter>
    ForwIter uninitialized_copy_n(InputIter pos, Size num,
                                  ForwIter dest)
    {
        typedef typename iterator_traits<ForwIter>::value_type VT;
        ForwIter save(dest);
        try {
            for (; num > 0; ++pos, ++dest, --num) {
                ::new (static_cast<void*>(&*dest)) VT(*pos);
            }
            return dest;
        }
        catch (...) {
            for (; save != dest; ++save) {
                save->~VT();
            }
            throw;
        }
    }
}
```

- 自 C++11 起提供。

