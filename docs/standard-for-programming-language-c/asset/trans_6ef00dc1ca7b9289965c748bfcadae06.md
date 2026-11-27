

comparison function for Key is a refinement 257 of the partition into equivalent-key groups produced by Pred.

- 13 无序关联容器的迭代器类型 iterator 和 const_iterator 至少属于前向迭代器类别。对于键类型和值类型相同的无序关联容器，iterator 和 const_iterator 都是常量迭代器。

- 14 insert 和 emplace 成员不得影响对容器元素的引用的有效性，但可能使指向容器的所有迭代器失效。erase 成员仅使指向已删除元素的迭代器和引用失效，并保留未删除元素的相对顺序。

- 15 如果 (N+n) < z * B，insert 和 emplace 成员不得影响迭代器的有效性。其中，N 是插入操作前容器中的元素数量，n 是插入的元素数量，B 是容器的桶数量，z 是容器的最大负载因子。

- 16 extract 成员仅使指向已删除元素的迭代器失效，并保留未删除元素的相对顺序；指向已删除元素的指针和引用仍然有效。但是，在元素由 node_type 拥有期间，通过此类指针和引用访问该元素是未定义行为。如果元素在由 node_type 拥有期间获得的引用和指针，在元素成功插入后将失效。

### 23.2.7.1 异常安全保证 [unord.req.except]

- 1 对于无序关联容器，没有 clear() 函数会抛出异常。erase(k) 不会抛出异常，除非该异常由容器的 Hash 或 Pred 对象（如果有）抛出。

- 2 对于无序关联容器，如果在插入单个元素的 insert 或 emplace 函数中，由容器哈希函数以外的任何操作抛出异常，则插入无效。

- 3 对于无序关联容器，没有 swap 函数会抛出异常，除非该异常由容器的 Hash 或 Pred 对象（如果有）的 swap 抛出。

- 4 对于无序关联容器，如果从 rehash() 函数中抛出异常，且该异常不是由容器的哈希函数或比较函数抛出的，则 rehash() 函数无效。

## 23.3 序列容器 [sequences]

### 23.3.1 总则 [sequences.general]

- 1 头文件 <array>、<deque>、<forward_list>、<list> 和 <vector> 定义了满足序列容器要求的类模板。

### 23.3.2 头文件 <array> 概要 [array.syn]

```
#include <initializer_list>
// 23.3.7, class template array
template <class T, size_t N> struct array;
template <class T, size_t N>
bool operator==(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
bool operator!=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
bool operator<(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
bool operator>(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
bool operator<=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
bool operator>=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
void swap(array<T, N>& x, array<T, N>& y) noexcept(noexcept(x.swap(y)));

template <class T> class tuple_size;
template <size_t I, class T> class tuple_element;
template <class T, size_t N>
struct tuple_size<array<T, N>>;
template <size_t I, class T, size_t N>
struct tuple_element<I, array<T, N>>;
template <size_t I, class T, size_t N>
constexpr T& get(array<T, N>& t) noexcept;
template <size_t I, class T, size_t N>
constexpr T&& get(array<T, N>&& t) noexcept;
template <size_t I, class T, size_t N>
constexpr const T& get(const array<T, N>& t) noexcept;
template <size_t I, class T, size_t N>
constexpr const T&& get(const array<T, N>&& t) noexcept;
```

257) 如果没有两个比较相等的对象落入不同的分区，则相等比较是分区的一种细化。

### 23.3.3 头文件 <deque> 概要 [deque.syn]

```
#include <initializer_list>

namespace std {
  // 23.3.8, class template deque
  template <class T, class Allocator = allocator<T>> class deque;

  template <class T, class Allocator>
    bool operator==(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
  template <class T, class Allocator>
    bool operator!=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
  template <class T, class Allocator>
    bool operator<(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
  template <class T, class Allocator>
    bool operator>(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
  template <class T, class Allocator>
    bool operator<=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
  template <class T, class Allocator>
    bool operator>=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);

  template <class T, class Allocator>
    void swap(deque<T, Allocator>& x, deque<T, Allocator>& y)
      noexcept(noexcept(x.swap(y)));

  namespace pmr {
    template <class T>
      using deque = std::deque<T, polymorphic_allocator<T>>;
  }
}
```

### 23.3.4 头文件 <forward_list> 概要 [forward_list.syn]

```
#include <initializer_list>

namespace std {
  // 23.3.9, class template forward_list
  template <class T, class Allocator = allocator<T>> class forward_list;
  template <class T, class Allocator>
  bool operator==(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
  template <class T, class Allocator>
  bool operator!=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
  template <class T, class Allocator>
  bool operator<(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
  template <class T, class Allocator>
  bool operator<=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
  template <class T, class Allocator>
  bool operator>(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
  template <class T, class Allocator>
  bool operator>=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);

  template <class T, class Allocator>
  void swap(forward_list<T, Allocator>& x, forward_list<T, Allocator>& y)
  noexcept(noexcept(x.swap(y)));
}
```

```
namespace pmr {
template <class T>
using forward_list = std::forward_list<T, polymorphic_allocator<T>>;
}
```

### 23.3.5 头文件 <list> 概要

```
#include <initializer_list>

namespace std {
// 23.3.10, class template list
template <class T, class Allocator = allocator<T>> class list;
template <class T, class Allocator>
bool operator==(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator!=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>=(const list<T, Allocator>& x, const list<T, Allocator>& y);

template <class T, class Allocator>
void swap(list<T, Allocator>& x, list<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));

namespace pmr {
template <class T>
using list = std::list<T, polymorphic_allocator<T>>;
}
}
```

### 23.3.6 头文件 <vector> 概要

```
#include <initializer_list>

namespace std {
// 23.3.11, class template vector
template <class T, class Allocator = allocator<T>> class vector;
template <class T, class Allocator>
  bool operator==(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
  bool operator!=(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
  bool operator<(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
  bool operator>(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
  bool operator<=(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
  bool operator>=(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
  void swap(vector<T, Allocator>& x, vector<T, Allocator>& y)
    noexcept(noexcept(x.swap(y)));
}
```

```
// 23.3.12, class vector<bool>
template <class Allocator> class vector<bool, Allocator>;
```

```
// hash support
template <class T> struct hash;
template <class Allocator> struct hash<vector<bool, Allocator>>;
```

```
namespace pmr {
  template <class T>
    using vector = std::vector<T, polymorphic_allocator<T>>;
}
```

### 23.3.7 类模板 array

### 23.3.7.1 类模板 array 概述

- 1 头文件 <array> 定义了一个用于存储固定大小对象序列的类模板。数组是一个连续容器（23.2.1）。array<T, N> 的实例存储 N 个类型为 T 的元素，因此 size() == N 是一个不变量。

- 2 数组是一个聚合体（8.6.1），可以用最多 N 个类型可转换为 T 的元素进行列表初始化。

- 3 数组满足容器和可逆容器（23.2）的所有要求，但默认构造的数组对象不为空，且 swap 不是常数复杂度。数组满足序列容器（23.2.3）的部分要求。此处仅对未在上述表格之一中描述的 array 操作以及具有额外语义信息的操作提供说明。

```
namespace std {
  template <class T, size_t N>
  struct array {
    // types:
    using value_type      = T;
    using pointer         = T*;
    using const_pointer   = const T*;
    using reference       = T&;
    using const_reference = const T&;
    using size_type       = size_t;
```

