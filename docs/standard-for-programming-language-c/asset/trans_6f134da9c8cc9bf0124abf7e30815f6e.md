

reference_wrapper<T> 具有弱结果类型 (D.7.1)。如果 T 是函数类型，result_type 应为 T 的返回类型的同义词。

模板特化 reference_wrapper<T> 仅在类型 T 为以下任一类型时，才应定义名为 argument_type 的嵌套类型，作为 T1 的同义词：

- 一个函数类型或接受类型为 T1 的一个参数的函数指针
- 一个指向成员函数 R T0::f cv 的指针（其中 cv 表示成员函数的 cv-限定符）；类型 T1 为 cv T0*
- 一个类类型，其中限定 ID T::argument_type 有效并表示一种类型 (14.8.2)；类型 T1 为 T::argument_type。

模板实例化 reference_wrapper<T> 仅在类型 T 为以下任一类型时，才应定义两个名为 first_argument_type 和 second_argument_type 的嵌套类型，分别作为 T1 和 T2 的同义词：

- 一个函数类型或接受两个参数（类型分别为 T1 和 T2）的函数指针
- 一个指向成员函数 R T0::f(T2) cv 的指针（其中 cv 表示成员函数的 cv-限定符）；类型 T1 为 cv T0*
- 一个类类型，其中限定 ID T::first_argument_type 和 T::second_argument_type 均有效且均表示一种类型 (14.8.2)；类型 T1 为 T::first_argument_type，类型 T2 为 T::second_argument_type。

所有启用的 hash<Key> 特化（hash (20.14.15)）均提供两个嵌套类型 result_type 和 argument_type，它们分别应为 size_t 和 Key 的同义词。

通过调用 bind(f, bound_args ...) (20.14.11.3) 返回的转发调用包装器 g 应具有弱结果类型 (D.7.1)。

通过调用 bind<R>(f, bound_args ...) (20.14.11.3) 返回的转发调用包装器 g 应定义一个嵌套 result_type，作为 R 的同义词。

来自调用 mem_fn(pm) 返回的简单调用包装器应具有一个嵌套类型 result_type，当 pm 是指向成员函数的指针时，该类型为 pm 的返回类型的同义词。

当 pm 是带有 cv-限定符 cv 且不接受参数的指向成员函数的指针时，来自调用 mem_fn(pm) 返回的简单调用包装器应定义两个名为 argument_type 和 result_type 的嵌套类型，分别作为 cv T* 和 Ret 的同义词，其中 Ret 是 pm 的返回类型。

当 pm 是带有 cv-限定符 cv 且接受一个类型为 T1 的参数的指向成员函数的指针时，来自调用 mem_fn(pm) 返回的简单调用包装器应定义三个名为 first_argument_type、second_argument_type 和 result_type 的嵌套类型，分别作为 cv T*、T1 和 Ret 的同义词，其中 Ret 是 pm 的返回类型。

除第 23 条规定的名称外，还定义了以下成员名称：

```cpp
namespace std {
template <class Key, class T, class Compare, class Allocator>
class map<Key, T, Compare, Allocator>::value_compare {
public:
using result_type = bool;
using first_argument_type = value_type;
using second_argument_type = value_type;
};
template <class Key, class T, class Compare, class Allocator>
class multimap<Key, T, Compare, Allocator>::value_compare {
public:
using result_type = bool;
using first_argument_type = value_type;
using second_argument_type = value_type;
};
};
```

## D.7.3 否定器 [depr.negators]

- 1. 头文件 <functional> 有以下补充：

```cpp
namespace std {
template <class Predicate> class unary_negate;
template <class Predicate>
constexpr unary_negate<Predicate> not1(const Predicate&);
template <class Predicate> class binary_negate;
template <class Predicate>
constexpr binary_negate<Predicate> not2(const Predicate&);
}
```

- 2. 否定器 not1 和 not2 分别接受一元谓词和二元谓词，并返回它们的逻辑否定 (5.3.1)。

```cpp
template <class Predicate>
class unary_negate {
public:
constexpr explicit unary_negate(const Predicate& pred);
constexpr bool operator()(const typename Predicate::argument_type& x) const;
using argument_type = typename Predicate::argument_type;
using result_type = bool;
};
constexpr bool operator()(const typename Predicate::argument_type& x) const;
```

- 3. 返回：!pred(x)。

```cpp
template <class Predicate>
constexpr unary_negate<Predicate> not1(const Predicate& pred);
```

- 4. 返回：unary_negate<Predicate>(pred)。

```cpp
template <class Predicate>
class binary_negate {
public:
constexpr explicit binary_negate(const Predicate& pred);
constexpr bool operator()(const typename Predicate::first_argument_type& x,
const typename Predicate::second_argument_type& y) const;
using first_argument_type = typename Predicate::first_argument_type;
using second_argument_type = typename Predicate::second_argument_type;
using result_type = bool;
};
constexpr bool operator()(const typename Predicate::first_argument_type& x,
const typename Predicate::second_argument_type& y) const;
```

- 5. 返回：!pred(x, y)。

```cpp
template <class Predicate>
constexpr binary_negate<Predicate> not2(const Predicate& pred);
```

- 6. 返回：binary_negate<Predicate>(pred)。

## D.8 默认分配器 [depr.default.allocator]

- 1. 除 20.10.9 规定的内容外，还定义了以下成员和显式类模板特化：

```cpp
namespace std {
// specialization for void:
template <> class allocator<void> {
public:
    using value_type = void;
    using pointer = void*;
    using const_pointer = const void*;
    // reference-to-void members are impossible.
    template <class U> struct rebind { using other = allocator<U>; };
};

template <class T> class allocator {
public:
    using size_type = size_t;
    using difference_type = ptrdiff_t;
    using pointer = T*;
    using const_pointer = const T*;
    using reference = T&;
    using const_reference = const T&;
    template <class U> struct rebind { using other = allocator<U>; };

    T* address(T& x) const noexcept;
    const T* address(const T& x) const noexcept;

    T* allocate(size_t n, const void* hint);

    template <class U, class... Args>
    void construct(U* p, Args&&... args);
    template <class U>
    void destroy(U* p);

    size_t max_size() const noexcept;
};

T* address(T& x) const noexcept;
const T* address(const T& x) const noexcept;
}
```

- 2. 返回：addressof(x)。

```cpp
T* allocate(size_t n, const void* hint);
```

- 3. 返回：指向大小为 n * sizeof(T) 的存储数组初始元素的指针，该存储适当对齐以供类型 T 的对象使用。是否支持过度对齐类型由实现定义 (3.11)。

- 4. 备注：存储通过调用 ::operator new(std::size_t) (18.6.2) 获得，但未指定何时或调用多少次此函数。

- 5. 抛出：如果无法获得存储，则抛出 bad_alloc。

```cpp
template <class U, class... Args>
void construct(U* p, Args&&... args);
```

- 6. 效果：仿佛通过 ::new((void *)p) U(std::forward<Args>(args)...)；

```cpp
template <class U>
void destroy(U* p);
```

- 7. 效果：仿佛通过 p->~U()；

```cpp
size_t max_size() const noexcept;
```

- 8. 返回：调用 allocate(N, 0) 可能成功的最大 N 值。

## D.9 原始存储迭代器 [depr.storage.iterator]

头文件 <memory> 有以下补充：

```cpp
namespace std {
template <class OutputIterator, class T>
class raw_storage_iterator {
public:
using iterator_category = output_iterator_tag;
using value_type = void;
using difference_type = void;
using pointer = void;
using reference = void;

explicit raw_storage_iterator(OutputIterator x);

raw_storage_iterator& operator*();
raw_storage_iterator& operator=(const T& element);
raw_storage_iterator& operator=(T&& element);
raw_storage_iterator operator++(int);
OutputIterator base() const;
};
}
```

模板参数 OutputIterator 必须满足：其 operator* 返回一个对象，该对象定义了 operator& 并返回指向 T 的指针，并且还必须满足输出迭代器的要求 (24.2.4)。

```cpp
explicit raw_storage_iterator(OutputIterator x);
```

- 效果：将迭代器初始化为指向 x 所指向的同一个值。

```cpp
raw_storage_iterator& operator*();
```

- 返回：*this

```cpp
raw_storage_iterator& operator=(const T& element);
```

- 要求：T 必须是可拷贝构造的。

- 效果：在迭代器指向的位置从 element 构造一个值。

- 返回：对迭代器的引用。

```cpp
raw_storage_iterator& operator=(T&& element);
```

- 要求：T 必须是可移动构造的。

- 效果：在迭代器指向的位置从 std::move(element) 构造一个值。

