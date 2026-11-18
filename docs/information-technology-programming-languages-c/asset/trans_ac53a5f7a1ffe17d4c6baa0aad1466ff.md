

## 表 88 — 可选序列容器操作（续）

| Expression | Return type | Operational semantics | Container |
| :--- | :--- | :--- | :--- |
| a.emplace_back(args) | reference | 使用 std::forward<Args>(args) 构造的类型 T 的对象追加到末尾... | deque, list, vector |
| a.push_front(t) | void | 在开头插入 t 的副本。 | deque, forward_list, list |
| a.push_front(rv) | void | 在开头插入 rv 的副本。 | deque, forward_list, list |
| a.push_back(t) | void | 在末尾追加 t 的副本。 | basic_string, deque, list, vector |
| a.push_back(rv) | void | 在末尾追加 rv 的副本。 | basic_string, deque, list, vector |
| a.pop_front() | void | 销毁第一个元素。 | deque, forward_list, list |
| a.pop_back() | void | 销毁最后一个元素。 | basic_string, deque, list, vector |
| a[n] | reference; 常量 a 的 const_reference | *(a.begin() + n) | basic_string, array, deque, vector |
| a.at(n) | reference; 常量 a 的 const_reference | *(a.begin() + n) | basic_string, array, deque, vector |

- 15 成员函数 `at()` 提供对容器元素的边界检查访问。如果 `n >= a.size()`，`at()` 抛出 `out_of_range`。

## 26.2.4 节点句柄 [container.node]

### 26.2.4.1 node_handle 概述 [container.node.overview]

- 1 节点句柄是一个对象，它从关联容器（26.2.6）或无序关联容器（26.2.7）接受单个元素的所有权。它可用于将该所有权转移到具有兼容节点的另一个容器。具有兼容节点的容器具有相同的节点句柄类型。元素可以在表 89 同一行中的容器类型之间双向传输。

- 2 如果节点句柄非空，则它包含一个分配器，该分配器等于提取元素时容器的分配器。如果节点句柄为空，则它不包含分配器。

## 表 89 — 具有兼容节点的容器类型

| map<K, T, C1, A> | map<K, T, C2, A> |
| :--- | :--- |
| map<K, T, C1, A> | multimap<K, T, C2, A> |
| set<K, C1, A> | set<K, C2, A> |
| set<K, C1, A> | multiset<K, C2, A> |
| unordered_map<K, T, H1, E1, A> | unordered_map<K, T, H2, E2, A> |
| unordered_map<K, T, H1, E1, A> | unordered_multimap<K, T, H2, E2, A> |
| unordered_set<K, H1, E1, A> | unordered_set<K, H2, E2, A> |
| unordered_set<K, H1, E1, A> | unordered_multiset<K, H2, E2, A> |

类 `node_handle` 仅用于说明。实现可以提供等效功能，而无需提供名为该类的类。

如果为 `pair<const Key, T>` 或 `pair<Key, T>` 存在用户定义的特化，其中 Key 是容器的 `key_type`，T 是容器的 `mapped_type`，则涉及节点句柄的操作行为未定义。

```cpp
template<unspecified>
class node_handle {
public:
    // These type declarations are described in Tables 90 and 91.
    using value_type = see below; // not present for map containers
    using key_type = see below; // not present for set containers
    using mapped_type = see below; // not present for set containers
    using allocator_type = see below;

private:
    using container_node_type = unspecified;
    using ator_traits = allocator_traits<allocator_type>;

    typename ator_traits::rebind_traits<container_node_type>::pointer ptr_;
    optional<allocator_type> alloc_;

public:
    constexpr node_handle() noexcept : ptr_(), alloc_() {}
    ~node_handle();
    node_handle(node_handle&&) noexcept;
    node_handle& operator=(node_handle&&);

    value_type value() const; // not present for map containers
    key_type& key() const; // not present for set containers
    mapped_type& mapped() const; // not present for set containers

    allocator_type get_allocator() const;
    explicit operator bool() const noexcept;
    bool empty() const noexcept;

    void swap(node_handle&)
    noexcept(ator_traits::propagate_on_container_swap::value ||
             ator_traits::is_always_equal::value);

    friend void swap(node_handle& x, node_handle& y) noexcept(noexcept(x.swap(y))) {
        x.swap(y);
    }
};
```

### 26.2.4.2 node_handle 构造函数、拷贝和赋值 [container.node.cons]

```
node_handle(node_handle&& nh) noexcept;
```

- 1 效果：构造一个 node_handle 对象，使用 nh.ptr_ 初始化 ptr_。使用 nh.alloc_ 移动构造 alloc_。将 nullptr 赋给 nh.ptr_，并将 nullopt 赋给 nh.alloc_。

```
node_handle& operator=(node_handle&& nh);
```

- 2 要求：!alloc_ 为真，或者 alloc_traits::propagate_on_container_move_assignment 为 true，或者 alloc_ == nh.alloc_。

- 3 效果：

  (3.1) — 如果 ptr_ != nullptr，则通过调用 alloc_traits::destroy 销毁 ptr_ 指向的 container_node_type 对象中的 value_type 子对象，然后通过调用 alloc_traits::rebind_traits<container_node_type>::deallocate 释放 ptr_。

  (3.2) — 将 nh.ptr_ 赋给 ptr_。

  (3.3) — 如果 !alloc_ 为真或 alloc_traits::propagate_on_container_move_assignment 为 true，则将 nh.alloc_ 移动赋给 alloc_。

  (3.4) — 将 nullopt 赋给 nh.ptr_，并将 nullopt 赋给 nh.alloc_。

- 4 返回：*this。

- 5 抛出：无。

### 26.2.4.3 node_handle 析构函数 [container.node.dtor]

```
~node_handle();
```

- 1 效果：如果 ptr_ != nullptr，则通过调用 alloc_traits::destroy 销毁 ptr_ 指向的 container_node_type 对象中的 value_type 子对象，然后通过调用 alloc_traits::rebind_traits<container_node_type>::deallocate 释放 ptr_。

### 26.2.4.4 node_handle 观察者 [container.node.observers]

```
value_type& value() const;
```

- 1 要求：empty() == false。

- 2 返回：对 ptr_ 指向的 container_node_type 对象中的 value_type 子对象的引用。

- 3 抛出：无。

```
key_type& key() const;
```

- 4 要求：empty() == false。

- 5 返回：对 ptr_ 指向的 container_node_type 对象中的 value_type 子对象的 key_type 成员的非 const 引用。

- 6 抛出：无。

- 7 备注：允许通过返回的引用修改键。

```
mapped_type& mapped() const;
```

- 8 要求：empty() == false。

返回：对 ptr_ 指向的 container_node_type 对象中的 value_type 子对象的 mapped_type 成员的引用。
抛出：无。

```
allocator_type get_allocator() const noexcept;
```

要求：empty() == false；
返回：*alloc_。
抛出：无。

```
explicit operator bool() const noexcept;
```

返回：ptr_ != nullptr。

```
bool empty() const noexcept;
```

返回：ptr_ == nullptr。

### 26.2.4.5 node_handle 修改器 [container.node.modifiers]

```
void swap(node_handle& nh) noexcept(ator_traits::propagate_on_container_swap::value ||
                                     ator_traits::is_always_equal::value);
```

要求：!alloc_ 或 !nh.alloc_ 或 ator_traits::propagate_on_container_swap::value 为 true，或者 alloc_ == nh.alloc_。
效果：调用 swap(ptr_, nh.ptr_)。如果 !alloc_ 或 !nh.alloc_ 或 ator_traits::propagate_on_container_swap 为 true，则调用 swap(alloc_, nh.alloc_)。

## 26.2.5 插入返回类型 [container.insert.return]

具有唯一键的关联容器和具有唯一键的无序容器具有一个名为 insert 的成员函数，它返回嵌套类型 insert_return_type。该返回类型是本小节指定类型的特化。

```cpp
template <class Iterator, class NodeType>
struct INSERT_RETURN_TYPE
{
    Iterator position;
    bool inserted;
    NodeType node;
};
```

名称 INSERT_RETURN_TYPE 仅用于说明。INSERT_RETURN_TYPE 具有上述指定的模板参数、数据成员和特殊成员。它没有除指定者之外的基类或成员。

## 26.2.6 关联容器 [associative.reqmts]

关联容器基于键提供快速数据检索。库提供四种基本的关联容器：set、multiset、map 和 multimap。

每个关联容器都参数化为 Key 和一个排序关系 Compare，该关系在 Key 的元素上诱导严格弱序（28.7）。此外，map 和 multimap 将任意映射类型 T 与 Key 关联。类型 Compare 的对象称为容器的比较对象。

短语“键的等价”意味着比较所强加的等价关系，而不是键上的 operator==。也就是说，如果对于比较，两个键 k1 和 k2 被视为等价

