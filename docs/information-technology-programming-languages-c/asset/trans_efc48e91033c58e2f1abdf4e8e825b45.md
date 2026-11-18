

## 26.3.2 头文件 <array> 概要 [array.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.7, class template array
template <class T, size_t N> struct array;
template <class T, size_t N> struct tuple_size<array<T, N>>;
template <size_t I, class T, size_t N> struct tuple_element<I, array<T, N>>;

template <class T, size_t N>
  constexpr bool operator==(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator!=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator<(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator>(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator<=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator>=(const array<T, N>& x, const array<T, N>& y);

template <class T, size_t N>
  void swap(array<T, N>& x, array<T, N>& y) noexcept(noexcept(x.swap(y)));

template <class T, size_t N>
  constexpr T& get(array<T, N>&) noexcept;
template <class T, size_t N>
  constexpr T&& get(array<T, N>&&) noexcept;
template <class T, size_t N>
  constexpr const T& get(const array<T, N>&) noexcept;
template <class T, size_t N>
  constexpr const T&& get(const array<T, N>&&) noexcept;
}
```

## 26.3.3 头文件 <deque> 概要 [deque.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.8, class template deque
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
}

namespace pmr {
template <class T>
using deque = std::deque<T, polymorphic_allocator<T>>;
}
```

## 26.3.4 头文件 <forward_list> 概要 [forward_list.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.9, class template forward_list
template <class T, class Allocator = allocator<T>> class forward_list;
template <class T, class Allocator>
bool operator==(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator!=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
void swap(forward_list<T, Allocator>& x, forward_list<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));
}

namespace pmr {
template <class T>
using forward_list = std::forward_list<T, polymorphic_allocator<T>>;
}
```

## 26.3.5 头文件 <list> 概要 [list.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.10, class template list
template <class T, class Allocator = allocator<T>> class list;
template <class T, class Allocator>
bool operator==(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator!=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
void swap(list<T, Allocator>& x, list<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));
}

namespace pmr {
  template <class T>
  using list = std::list<T, polymorphic_allocator<T>>;
}
```

## 26.3.6 头文件 <vector> 概要 [vector.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.11, class template vector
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

// 26.3.12, class vector<bool>
template <class Allocator> class vector<bool, Allocator>;

// hash support
template <class T> struct hash;
template <class Allocator> struct hash<vector<bool, Allocator>>;

namespace pmr {
template <class T>
using vector = std::vector<T, polymorphic_allocator<T>>;
}
```

## 26.3.7 类模板 array [array]

## 26.3.7.1 类模板 array 概述 [array.overview]

- 1 头文件 <array> 定义了一个用于存储固定大小对象序列的类模板。数组是一个连续容器（26.2.1）。array<T, N> 的实例存储 N 个类型为 T 的元素，因此 size() == N 是一个不变量。

- 2 数组是一个聚合类型（11.6.1），可以用最多 N 个类型可转换为 T 的元素进行列表初始化。

- 3 数组满足容器和可逆容器（26.2）的所有要求，但默认构造的数组对象不为空，且 swap 不是常数复杂度。数组满足序列容器（26.2.3）的一些要求。此处仅对未在上述表格之一中描述的 array 操作，以及具有额外语义信息的操作提供说明。

```cpp
namespace std {
template <class T, size_t N>
struct array {
  // types:
  using value_type        = T;
  using pointer           = T*;
  using const_pointer     = const T*;
  using reference         = T&;
  using const_reference   = const T&;
  using size_type         = size_t;
  using difference_type   = ptrdiff_t;
  using iterator          = implementation-defined; // see 26.2
  using const_iterator    = implementation-defined; // see 26.2
  using reverse_iterator  = std::reverse_iterator<iterator>;
  using const_reverse_iterator = std::reverse_iterator<const_iterator>;

  // no explicit construct/copy/destroy for aggregate type
  void fill(const T& u);
  void swap(array&) noexcept(is_nothrow_swappable_v<T>);

  // iterators:
  constexpr iterator        begin() noexcept;
  constexpr const_iterator  begin() const noexcept;
  constexpr iterator        end() noexcept;
  constexpr const_iterator  end() const noexcept;
  constexpr reverse_iterator        rbegin() noexcept;
  constexpr const_reverse_iterator  rbegin() const noexcept;
  constexpr reverse_iterator        rend() noexcept;
  constexpr const_reverse_iterator  rend() const noexcept;
  constexpr const_iterator        cbegin() const noexcept;
  constexpr const_iterator        cend() const noexcept;
  constexpr const_reverse_iterator  crbegin() const noexcept;
  constexpr const_reverse_iterator  crend() const noexcept;

  // capacity:
  constexpr bool      empty() const noexcept;
  constexpr size_type size() const noexcept;
  constexpr size_type max_size() const noexcept;

  // element access:
  constexpr reference       operator[](size_type n);
  constexpr const_reference operator[](size_type n) const;
  constexpr reference       at(size_type n);
  constexpr const_reference at(size_type n) const;
  constexpr reference       front();
  constexpr const_reference front() const;
  constexpr reference       back();
  constexpr const_reference back() const;
};
}
```

