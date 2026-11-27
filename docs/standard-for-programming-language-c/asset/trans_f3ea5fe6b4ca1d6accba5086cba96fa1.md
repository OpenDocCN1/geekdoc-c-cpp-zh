

- 5 从 a.insert(p, t) 返回的迭代器指向插入到 a 中的 t 的副本。

- 6 从 a.insert(p, rv) 返回的迭代器指向插入到 a 中的 rv 的副本。

- 7 从 a.insert(p, n, t) 返回的迭代器指向插入到 a 中的第一个元素的副本，如果 n == 0 则指向 p。

- 8 从 a.insert(p, i, j) 返回的迭代器指向插入到 a 中的第一个元素的副本，如果 i == j 则指向 p。

- 9 从 a.insert(p, il) 返回的迭代器指向插入到 a 中的第一个元素的副本，如果 il 为空则指向 p。

- 10 从 a.emplace(p, args) 返回的迭代器指向从 args 构造并插入到 a 中的新元素。

- 11 从 a.erase(q) 返回的迭代器指向在擦除元素之前紧随 q 之后的元素。如果不存在这样的元素，则返回 a.end()。

- 12 由 a.equal_range(q1, q2) 返回的迭代器指向在擦除任何元素之前 q2 所指向的元素。如果不存在这样的元素，则返回 a.end()。

- 13 对于本章和第 21 章中定义的每个序列容器：

- (13.1) — 如果使用不符合输入迭代器要求的类型 InputIterator 调用构造函数

```cpp
template <class InputIterator>
X(InputIterator first, InputIterator last,
  const allocator_type& alloc = allocator_type());
```

则该构造函数不参与重载决议。

- (13.2) — 如果使用不符合输入迭代器要求的类型 InputIterator 调用形式为：

```cpp
template <class InputIterator>
return-type F(const_iterator p, InputIterator first, InputIterator last); // such as insert
```

```cpp
template <class InputIterator>
return-type F(InputIterator first, InputIterator last); // such as append, assign
```

```cpp
template <class InputIterator>
return-type F(const_iterator i1, const_iterator i2,
  InputIterator first, InputIterator last); // such as replace
```

的成员函数，则这些函数不参与重载决议。

- 14 实现确定某类型不能作为输入迭代器的程度未指定，但最小整型不得作为输入迭代器。

- 15 表 88 列出了为某些序列容器类型提供但未为其他类型提供的操作。实现应为“容器”列中显示的所有容器类型提供这些操作，并应实现它们以摊销常数时间。

表 88 — 可选序列容器操作

| Expression | Return type | Operational semantics | Container |
| --- | --- | --- | --- |
| a.front() | 引用；常量 a 的 const_reference | *a.begin() | basic_string, array, deque, forward_list, list, vector |
| a.back() | 引用；常量 a 的 const_reference | { auto tmp = a.end(); --tmp; return *tmp; } | basic_string, array, deque, list, vector |
| a.emplace_front(args) | 引用 | 在前插入一个使用 std::forward<Args>(args) 构造的类型 T 的对象。要求：T 必须能从 args 在 X 中就地构造。返回：a.front()。 | deque, forward_list, list |
| a.emplace_back(args) | 引用 | 在末尾追加一个使用 std::forward<Args>(args) 构造的类型 T 的对象。要求：T 必须能从 args 在 X 中就地构造。对于 vector，T 还必须能移动插入到 X。返回：a.back()。 | deque, list, vector |
| a.push_front(t) | 无 | 在前插入 t 的副本。要求：T 必须能拷贝插入到 X。 | deque, forward_list, list |
| a.push_front(rv) | 无 | 在前插入 rv 的副本。要求：T 必须能移动插入到 X。 | deque, forward_list, list |
| a.push_back(t) | 无 | 在末尾追加 t 的副本。要求：T 必须能拷贝插入到 X。 | basic_string, deque, list, vector |
| a.push_back(rv) | 无 | 在末尾追加 rv 的副本。要求：T 必须能移动插入到 X。 | basic_string, deque, list, vector |
| a.pop_front() | 无 | 销毁第一个元素。要求：a.empty() 应为 false。 | deque, forward_list, list |
| a.pop_back() | 无 | 销毁最后一个元素。要求：a.empty() 应为 false。 | basic_string, deque, list, vector |
| a[n] | 引用；常量 a 的 const_reference | *(a.begin() + n) | basic_string, array, deque, vector |
| a.at(n) | 引用；常量 a 的 const_reference | *(a.begin() + n) | basic_string, array, deque, vector |

## 23.2.4 节点句柄

### 23.2.4.1 node_handle 概览

### [container.node]

### [container.node.overview]

1 节点句柄是一个对象，它从关联容器（23.2.6）或无序关联容器（23.2.7）接受单个元素的所有权。它可用于将该所有权转移到具有兼容节点的另一个容器。具有兼容节点的容器具有相同的节点句柄类型。元素可以在表 89 同一行中的容器类型之间双向传输。

| Container type | Compatible container type |
| --- | --- |
| 容器类型 | 兼容容器类型 |
| map<K, T, C1, A> | map<K, T, C2, A> |
| map<K, T, C1, A> | multimap<K, T, C2, A> |
| set<K, C1, A> | set<K, C2, A> |
| set<K, C1, A> | multiset<K, C2, A> |
| unordered_map<K, T, H1, E1, A> | unordered_map<K, T, H2, E2, A> |
| unordered_map<K, T, H1, E1, A> | unordered_multimap<K, T, H2, E2, A> |
| unordered_set<K, H1, E1, A> | unordered_set<K, H2, E2, A> |
| unordered_set<K, H1, E1, A> | unordered_multiset<K, H2, E2, A> |

2 如果节点句柄不为空，则它包含在提取元素时与容器的分配器相等的分配器。如果节点句柄为空，则它不包含分配器。

3 类 node_handle 仅用于说明。实现可以提供等效功能，而无需提供名为此名的类。

4 如果对 pair<const Key, T> 或 pair<Key, T> 有用户定义的特化，其中 Key 是容器的 key_type，T 是容器的 mapped_type，则涉及节点句柄的操作的行为是未定义的。

```cpp
template<unspecified>
class node_handle {
public:
    // These type declarations are described in Tables 90 and 91.
    using value_type = see below; // not present for map containers
    using key_type = see below; // not present for set containers
    using mapped_type = see below;
    using allocator_type = see below; // not present for set containers

private:
    using container_node_type = unspecified;
    using allocator_traits = allocator_traits<allocator_type>;

    typename allocator_traits::rebind_traits<container_node_type>::pointer ptr_;
    optional<allocator_type> alloc_;

public:
    constexpr node_handle() noexcept : ptr_(), alloc_() {}
    ~node_handle();
    node_handle(node_handle&&) noexcept;
    node_handle& operator=(node_handle&&);

    value_type& value() const; // not present for map containers
    key_type& key() const; // not present for set containers
    mapped_type& mapped() const; // not present for set containers

    allocator_type get_allocator() const noexcept;
    explicit operator bool() const noexcept;
    bool empty() const noexcept;

    void swap(node_handle&)
    noexcept(allocator_traits::propagate_on_container_swap::value ||
    allocator_traits::is_always_equal::value);

    friend void swap(node_handle& x, node_handle& y) noexcept(noexcept(x.swap(y))) {
        x.swap(y);
    };
}
```

### 23.2.4.2 节点句柄构造函数、拷贝和赋值 [container.node.cons]

node_handle(node_handle&& nh) noexcept;
1 效果：使用 nh.ptr_ 初始化构造一个 node_handle 对象，使用 nh.alloc_ 移动构造 alloc_，并将 nullopt 赋给 nh.ptr_ 和 nh.alloc_。

node_handle& operator=(node_handle&& nh);
2 要求：!alloc_ 为真，或者 allocator_traits::propagate_on_container_move_assignment 为真，或者 alloc_ == nh.alloc_。
3 效果：如果 ptr_ != nullopt，则通过调用 allocator_traits::destroy 销毁 ptr_ 指向的 container_node_type 对象中的 value_type 子对象，然后通过调用 allocator_traits::rebind_traits<container_node_type>::deallocate 释放 ptr_。将 nh.ptr_ 赋给 ptr_。如果 !alloc_ 为真或 allocator_traits::propagate_on_container_move_assignment 为真，则将 nh.alloc_ 移动赋给 alloc_。将 nullopt 赋给 nh.ptr_ 和 nh.alloc_。
4 返回：*this。
5 抛出：无。

### 23.2.4.3 节点句柄析构函数 [container.node.dtor]

~node_handle();
1 效果：如果 ptr_ != nullopt，则通过调用 allocator_traits::destroy 销毁 ptr_ 指向的 container_node_type 对象中的 value_type 子对象，然后通过调用 allocator_traits::rebind_traits<container_node_type>::deallocate 释放 ptr_。

### 23.2.4.4 节点句柄观察者 [container.node.observers]

value_type& value() const;
1 要求：empty() == false。
2 返回：对 ptr_ 指向的 container_node_type 对象中的 value_type 子对象的引用。
3 抛出：无。

key_type& key() const;
4 要求：empty() == false。
5 返回：对 ptr_ 指向的 container_node_type 对象中的 value_type 子对象的 key_type 成员的非 const 引用。
6 抛出：无。

